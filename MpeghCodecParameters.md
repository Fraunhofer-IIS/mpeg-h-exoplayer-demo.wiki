# MPEG-H codec parameter handling in `PlayerActivity` of ExoPlayer via `MpeghCodecParameterConfigurer`

The MPEG-H decoder is controlled through the ExoPlayer codec parameter API (`CodecParameters`), available since [1.10.0][].

Communication goes both ways:

* **Set** - `player.setAudioCodecParameters(...)`: sends parameters to the decoder — passes MPEG-H system settings and ActionEvent XML commands to the [MPEG-H decoder extension][].
* **Get** - `player.addAudioCodecParametersChangeListener(...)`: receives updates from the decoder — delivers the MPEG-H AudioSceneConfig XML (audio scene description) from the [MPEG-H decoder extension][].

## Codec parameter keys

All keys are defined in `MpeghAudioRenderer` from the [MPEG-H decoder extension][]:

| Key | Direction | Type | Purpose |
|---|---|---|---|
| `CODEC_PARAM_MPEGH_UI_COMMAND` | player → decoder | String | to send ActionEvent XML for system settings and UI commands |
| `CODEC_PARAM_MPEGH_UI_CONFIG` | player ← decoder | String | to receive AudioSceneConfig XML for the current MPEG-H content |
| `CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER` | player ↔ decoder | ByteBuffer | bidirectional: to trigger the decoder to push current persistency state, or to receive an updated state after playback |

## Codec parameter initialization

All parameters are set in `initializePlayer()` via `MpeghCodecParameterConfigurer.configure(player, this::runOnUiThread, this::processOsdConfig)` in this order:

1. **Persistence buffer** - `CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER`: loaded from file if `<filesDir>/persistence.dump` exists
2. **System settings** - eight `CODEC_PARAM_MPEGH_UI_COMMAND` calls, one per setting (audio language, label language, accessibility mode, target loudness, DRC effect, album mode, boost factor, attenuation factor)

The member variables for the persistence buffer are declared as class member variables in the `MpeghCodecParameterConfigurer` and
are initialized in the constructor of the class. The `MpeghCodecParameterConfigurer` is initialized in the `PlayerActivity` before `initializePlayer()` is called:

```sh
  private final MpeghCodecParameterConfigurer mpeghCodecParameterConfigurer =
      new MpeghCodecParameterConfigurer();
```

The buffer size is application-defined. See [MPEG-H UI manager persistency handling][] for details on how the memory block is used and how many entries it can cover.

For the full initialization sequence see `PlayerActivity.java`:
`// region MPEG-H Codec Parameters Configurer: initialization` and `// region MPEG-H Codec Parameters: configuration`

## Codec parameter change listener

After the player is built, a listener is registered with a key filter for two keys:

* **`CODEC_PARAM_MPEGH_UI_CONFIG`** - receives MPEG-H AudioSceneConfig XML.
  * The MPEG-H UI manager (part of the [MPEG-H decoder extension][]) delivers a new scene config whenever MPEG-H track playback starts, a configuration change is detected in the bitstream, or the UI manager needs to push an updated config after user personalization.
  * The received XML is forwarded to the WebView via `processOsdConfig()` to display the MPEG-H UI.
* **`CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER`** - receives an updated UI state snapshot.
  * Delivered when the current item finishes playback. The snapshot is written back to `<filesDir>/persistence.dump`.

```sh
    ArrayList<String> filterKeys = new ArrayList<>();
    filterKeys.add(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_CONFIG);
    filterKeys.add(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER);

    player.addAudioCodecParametersChangeListener(codecParameters -> {
      if (codecParameters.get(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_CONFIG) != null) {
        // if an MPEG-H UI configuration change is detected, hand the configuration on to the
        // MPEG-H UI
            String osdXml = (String)Objects.requireNonNull(
                            codecParameters.get(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_CONFIG));
        Log.i(TAG, "AudioSceneConfig =\n");
        for (String t : osdXml.split("\n")) {
          Log.i(TAG, t);
        }
        uiThreadExecutor.accept(() -> osdConfigListener.accept(osdXml));
      }

      if (codecParameters.get(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER) != null) {
        byte[] persistenceSnapshot;
        synchronized (persistenceBufferLock) {
          ByteBuffer tmp = (ByteBuffer)codecParameters.get(
              MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_PERSISTENCE_BUFFER);
          if (tmp != null) {
            // Rewind (not clear()) before comparing: position resets to 0, but limit is left
            // alone since it already reflects each buffers real content length, not capacity.
            tmp.rewind();
            persistenceBuffer.rewind();
            if (!tmp.equals(persistenceBuffer)) {
              if (tmp.remaining() > persistenceBuffer.capacity()) {
                Log.w(
                    TAG, "MPEG-H UI persistence buffer (" + tmp.remaining()
                             + " bytes) exceeds the storage capacity ("
                             + persistenceBuffer.capacity() + " bytes); dropping update");
              } else {
                // Reopen the full capacity before writing: persistenceBuffers limit currently
                // reflects the *previous* contents length, which may be shorter than tmp even
                // though tmp still fits within the buffers actual capacity.
                persistenceBuffer.clear();
                persistenceBuffer.put(tmp);
                // Bound the buffer back down to just the bytes copied above (mirrors the flip()
                // in configure()), so remaining() reflects tmps real length, not the capacity.
                persistenceBuffer.flip();
              }
            }
          }
          // Snapshot the buffers current content into an independent array while still holding
          // the lock, so the snapshot is consistent with whatever was just written above instead
          // of racing a concurrent configure() call (on another thread) that repositions or
          // refills persistenceBuffer.
          persistenceBuffer.rewind();
          persistenceSnapshot = new byte[persistenceBuffer.remaining()];
          persistenceBuffer.get(persistenceSnapshot);
          persistenceBuffer.rewind();
        }

        String currentPersistenceStoragePath = MpeghPlaybackSettings.getPersistenceDumpPath();
        PERSISTENCE_WRITE_EXECUTOR.execute(
            () -> writePersistenceSnapshot(currentPersistenceStoragePath, persistenceSnapshot));
      }
    }, filterKeys);
```

For the full implementation see `MpeghCodecParameterConfigurer.java`

## Forwarding MPEG-H UI commands (ActionEvents) to the MPEG-H decoder extension

User interactions in the MPEG-H Browser UI (preset changes, object positioning, etc.) arrive in `PlayerActivity.java` via `onMpeghCommand()` as MPEG-H ActionEvent XML messages. The received UI commands will be passed directly to the MPEG-H UI manager component of the [MPEG-H decoder extension][].

```sh
@Override
public void onMpeghCommand(String command) {
  if (player != null) {
    CodecParameters.Builder codecParametersBuilder = new CodecParameters.Builder();
    codecParametersBuilder.setString(MpeghAudioRenderer.CODEC_PARAM_MPEGH_UI_COMMAND, command);
    player.setAudioCodecParameters(codecParametersBuilder.build());
  }
}
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Codec Parameters: UI command forwarding`

## Persistence buffer

The persistence buffer keeps user personalization settings (selected preset, object positions, ...) across sessions. The buffer format and lifecycle are defined by the [MPEG-H UI manager persistency handling][] spec.

* **File path:** `<filesDir>/persistence.dump` - `<filesDir>` is the app's internal files directory (`context.getFilesDir()`), resolved here via `MpeghPlaybackSettings.getPersistenceDumpPath()`
* **Buffer size:** 8192 bytes, allocated as a direct `ByteBuffer`
* **Load:** read from file at the start of `initializePlayer()`, when `mpeghCodecParameterConfigurer.configure(
          player, this::runOnUiThread, this::processOsdConfig)` is called, before any other parameters
* **Save:** written back inside the change listener whenever the decoder sends an updated buffer
* **Reset:** `MpeghPlaybackSettings.clearPersistency()` deletes the file - triggered from the settings menu in `SampleChooserActivity`

# Links

Additional information:
- [MPEG-H UI Manager XML format][]
- [MPEG-H decoder parameters][]
- [MPEG-H UI manager persistency handling][]

# Attributions

Android is a trademark of Google LLC.<br>
[AndroidX Media3](https://github.com/androidx/media) ExoPlayer is licensed under
[Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).

[1.10.0]: https://github.com/androidx/media/releases/tag/1.10.0
[MPEG-H decoder extension]: https://github.com/androidx/media/blob/release/libraries/decoder_mpegh/README.md
[MPEG-H UI Manager XML format]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-XML-format
[MPEG-H decoder parameters]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-decoder-parameters
[MPEG-H UI manager persistency handling]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-persistency-handling
