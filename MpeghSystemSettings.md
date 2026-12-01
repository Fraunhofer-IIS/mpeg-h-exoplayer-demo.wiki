# MPEG-H system settings implementation

MPEG-H system settings are content-independent user preferences that apply to any MPEG-H content.

MPEG-H system settings cover: 
* preferred audio and label language
* accessibility mode
* loudness and DRC settings (target device, effect type, album mode, boost/compress factors)

The settings menu also covers three application parameters:
* WebView UI scaling factor
* persistency cache management
* MPEG-H system settings reset to default values

All these settings are applied once during player initialization via codec parameters and persist across playback sessions.

<!-- > **TODO:** The OSD guidelines document is not published. A link could be added here -->

## Implementation example in the `demo-mpegh` module (`SampleChooserActivity.java`)

`SampleChooserActivity` was extended with an overflow menu that lets the user configure all MPEG-H system settings before starting playback.

![mpegh_settings](img_mpegh_settings.png)

### Settings overview

| Setting | UI element |  Parameter name | Default |
|---|---|---|---|
| Audio language | Single-choice list | `mpegh_audio_language_setting` | English (id=0) |
| Label language | Single-choice list | `mpegh_label_language_setting` | English (id=0) |
| Accessibility mode | Single-choice list | `mpegh_accessibility_mode_setting` | None (id=0) |
| Target loudness (device type) | Single-choice list | `mpegh_target_device_setting` | Mobile (id=2) |
| DRC effect type | Single-choice list | `mpegh_drc_setting` | Limited (id=5) |
| DRC album mode | Checkable toggle | `mpegh_album_mode` | false |
| DRC boost factor | SeekBar (0.0–1.0) | `mpegh_boost_factor` | 1.0 |
| DRC attenuation factor | SeekBar (0.0–1.0) | `mpegh_compress_factor` | 1.0 |
| WebView scaling factor | SeekBar (0.50–1.50) | `mpegh_webview_scaling_factor` | 0.5 |
| Reset persistency cache | Confirmation dialog | — | — |
| Reset MPEG-H settings | Confirmation dialog | — | — |

All settings are loaded in `MpeghPlaybackSettings.loadFromPreferences()` and
applied to the decoder in `PlayerActivity.initializePlayer()` via the `MpeghCodecParameterConfigurer` that calls 
`player.setAudioCodecParameters(...)`.

### Menu item registration (`onCreateOptionsMenu`)

The MPEG-H settings menu items are created and configured in `onCreateOptionsMenu()`. Each
setting gets its own `MenuItem` entry in the overflow menu.

The album mode item also gets a `setChecked()` call here to restore its toggle state from the
previously loaded DRC settings.

For the full implementation see `SampleChooserActivity.java`:
`// region MPEG-H System Settings: menu item registration`

### Settings dialog handler (`showMpeghSettings`)

`showMpeghSettings(MenuItem)` is called from `onOptionsItemSelected` for every MPEG-H menu item.
Each setting type uses a different dialog:

* **Single-choice list** (languages, accessibility, target device, DRC effect):
  `AlertDialog.Builder.setSingleChoiceItems()` with enum values as options. The selected index is
  written as `int` to SharedPreferences on OK.
* **Toggle** (album mode): toggled in place via `item.setChecked()`, written as `boolean`
  immediately — no dialog needed.
* **SeekBar dialog** (boost factor, attenuation factor, WebView scaling): custom `AlertDialog`
  containing a `SeekBar`. Values are stored as `float`.
* **Confirmation dialog** (persistency reset, MPEG-H settings reset): shows a warning and calls
  `MpeghPlaybackSettings.clearPersistency()` on OK for persistency reset, which deletes `<filesDir>/persistence.dump` or  `MpeghPlaybackSettings.resetMpeghSettings(this)` on OK for MPEG-H settings reset, which sets the MPEG-H settings to their respective default values.

See the full implementation in `SampleChooserActivity.java`:
`// region MPEG-H System Settings: settings dialog`

# Links

Additional information about MPEG-H system settings:
- [MPEG-H UI Manager XML format][]
- [MPEG-H decoder parameters][]

# Attributions

Android is a trademark of Google LLC.<br>
[AndroidX Media3](https://github.com/androidx/media) ExoPlayer is licensed under [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).


[MPEG-H UI Manager XML format]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-XML-format
[MPEG-H decoder parameters]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-decoder-parameters
