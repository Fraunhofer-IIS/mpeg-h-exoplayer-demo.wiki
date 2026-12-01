# MPEG-H Browser UI integration in PlayerMpeghWebViewFragment

The [MPEG-H Browser UI][] is a web-based renderer for MPEG-H interactive audio. `PlayerMpeghWebViewFragment` embeds it inside an Android `WebView` and manages the Java-JavaScript bridge: serving UI assets, forwarding the AudioSceneConfig, and routing user interactions back to the MPEG-H decoder.

![mpegh_browser_ui](img_mpegh_browser_ui.png)

For the MPEG-H Browser UI JavaScript API, see [App Integration][] and [WL App Demo][].

## Asset setup

The MPEG-H Browser UI is included as a prebuilt distribution in `assets/mpeg-h-browser-ui/` and served locally via `WebViewAssetLoader`.
`WebViewAssetLoader` maps `https://appassets.androidplatform.net/assets/` to the app's `assets/` folder:

```sh
final WebViewAssetLoader assetLoader =
    new WebViewAssetLoader.Builder()
        .addPathHandler("/assets/", new WebViewAssetLoader.AssetsPathHandler(requireContext()))
        .build();
```

### Remote-hosted Browser UI

The `application_webview_url` string in `strings_mpegh.xml` (see `strings_mpegh.xml`) can point to a remote server URL instead of the local assets path:

```sh
<!-- point to a remote server instead of local assets -->
<string name="application_webview_url" translatable="false">
    https://your-server.example.com/mpeg-h-browser-ui/index.html
</string>
```

`WebViewAssetLoader` only intercepts requests to `appassets.androidplatform.net`. Remote URLs pass through unchanged, so no other code changes are needed.

### Custom-built Browser UI

The prebuilt distribution in `assets/mpeg-h-browser-ui/` can be replaced with a custom build output from the [MPEG-H Browser UI][] project. Build instructions are available in the [MPEG-H Browser UI build process][].

After a successful build, copy the output into `assets/mpeg-h-browser-ui/` and rebuild the app.

## WebView setup

JavaScript must be enabled and the JS interface registered as `"Android"` - this is the JavaScript interface object name the MPEG-H Browser UI uses to call back into Java (`Android.sendCommand(...)`).
The URL is defined in `strings_mpegh.xml` (see `strings_mpegh.xml`) and loaded in `onCreateView`.

```sh
webView = view.findViewById(R.id.mpegh_webview);

webView.setWebViewClient(webViewClientLocal);

webView.setPadding(10, 10, 10, 10);
webView.setBackgroundColor(Color.TRANSPARENT);
webView.setLayerType(WebView.LAYER_TYPE_SOFTWARE, null);

WebSettings settings = webView.getSettings();
settings.setJavaScriptEnabled(true);
settings.setJavaScriptCanOpenWindowsAutomatically(true);
settings.setDomStorageEnabled(true);

settings.setUseWideViewPort(true);
settings.setLoadWithOverviewMode(true);

settings.setBuiltInZoomControls(false);
settings.setDisplayZoomControls(false);

webView.addJavascriptInterface(this, "Android");
webView.loadUrl(getString(R.string.application_webview_url));
webView.requestFocus();
```

The function `onCreateView(@NonNull LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)` that contains the region for the WebSettings also covers the WebView initialization (`view.findViewById()`, `setWebViewClient()`, URL loading, padding and background). See `PlayerMpeghWebViewFragment.java`:
`// region MPEG-H Browser UI: WebView setup`

## AudioSceneConfig reception

The callback containing the function `processOsdConfig(String osd)` is passed as parameter to the `MpeghCodecParameterConfigurer` when `mpeghCodecParameterConfigurer.configure(player, this::runOnUiThread, this::processOsdConfig)` is called from `PlayerActivity`. The callback function is called when the codec parameter change listener receives a new `CODEC_PARAM_MPEGH_UI_CONFIG` value (see [MPEG-H Codec Parameters](MpeghCodecParameters)).

Two code paths:
- If the WebView page has finished loading but is not yet initialized: calls `loadWebViewElements()` to initialize the MPEG-H Browser UI with the scene config.
- If the page is already initialized: calls `loadAudioScene()` directly via JavaScript.

```sh
public void processOsdConfig(String osd) {
    osdXml = osd;
    if (pageLoaded && !webViewInitialized) {
      loadWebViewElements();
    } else {
      webView.evaluateJavascript("loadAudioScene(" + JSONObject.quote(osdXml) + ");", null);
    }
}
```

`loadWebViewElements()` handles first-time initialization: it sets the preferred label languages and applies the WebView zoom factor from settings before calling `loadAudioScene()`:

```sh
private void loadWebViewElements() {
    webView.evaluateJavascript(
        "setPreferredLabelLanguages(["
            + JSONObject.quote(MpeghPlaybackSettings.getLabelLanguage().getShortString()) + "]);",
        null);
    webView.loadUrl("javascript:toggleAnimations(true);");
    webView.evaluateJavascript(
        "document.getElementById('mpegh-ui').style.zoom = "
            + MpeghPlaybackSettings.getWebViewScalingFactor() + ";loadAudioScene("
            + JSONObject.quote(osdXml) + ");",
        null);
    webViewInitialized = true;
}
```

For the full implementation see `PlayerMpeghWebViewFragment.java`:
`// region MPEG-H Browser UI: AudioSceneConfig reception`

## JavaScript interface

The MPEG-H Browser UI calls `Android.sendCommand(command)` with ActionEvent XML when the user makes any content personalization: preset selection, audio object selection, change of the object position, etc.

One special case is handled here directly: `AUDIO_LANGUAGE_SELECTED` events are parsed to keep the audio language preference in SharedPreferences in sync with selections made inside the MPEG-H Browser UI. All commands are then forwarded to `PlayerActivity` via `MpeghUiCommandListener.onMpeghCommand()`.

```sh
@JavascriptInterface
public void sendCommand(String command) {
    // sendCommand() is invoked by the WebView on its own thread, asynchronously with respect to
    // the fragment lifecycle: a call can arrive after this fragment has been detached (e.g. the
    // user navigated away right as the page posted a command). requireContext()/requireActivity()
    // would throw IllegalStateException in that case; use the non-throwing getters and bail out
    // instead, matching the defensive style already used elsewhere in this class.
    Context context = getContext();
    if (context == null) {
      return;
    }

    try {
      MpeghXmlConverter.ActionEvent actionEvent = MpeghXmlConverter.parseActionEvent(command);
      if (actionEvent != null
          && MpeghXmlConverter.UI_EVENT_TYPE.AUDIO_LANGUAGE_SELECTED.getValue()
                 == actionEvent.actionType) {
        SharedPreferences prefs = PreferenceManager.getDefaultSharedPreferences(context);
        SharedPreferences.Editor editor = prefs.edit();

        for (MpeghAudioLanguage audioLanguage : MpeghAudioLanguage.values()) {
          if (audioLanguage.getShortString().equals(actionEvent.paramText)) {
            MpeghPlaybackSettings.setAudioLanguage(audioLanguage);
            editor.putInt(
                MpeghPlaybackSettings.PREF_AUDIO_LANGUAGE,
                MpeghPlaybackSettings.getAudioLanguage().getID());
            editor.commit();
            break;
          }
        }
      }
    } catch (XmlPullParserException | IOException | NumberFormatException e) {
      Log.e(TAG, "Failed to parse MPEG-H UI command: " + command, e);
    }

    FragmentActivity activity = getActivity();
    if (activity != null) {
      activity.runOnUiThread(() -> {
        if (mUiListener != null) {
          mUiListener.onMpeghCommand(command);
        }
      });
    }
}
```

`MpeghUiCommandListener` is defined in `PlayerMpeghWebViewFragment` and implemented by `PlayerActivity`:

```sh
public interface MpeghUiCommandListener {
    /**
     * Called when the MPEG-H UI WebView sends a command.
     *
     * @param command String value containing the command
     */
    void onMpeghCommand(String command);
}
```

Register the listener after the fragment is attached:

```sh
mpeghWebViewFragment.setMpeghUiCommandListener(this);
```

For the full implementation see `PlayerMpeghWebViewFragment.java`:
`// region MPEG-H Browser UI: JavaScript interface`

## Key event handling (Android TV)

On Android TV, D-pad remote navigation must be forwarded to the MPEG-H Browser UI via JavaScript. `PlayerActivity` delegates incoming key events to the fragment via `dispatchKeyEvent()`. Each key maps to a `performKeyAction()` JavaScript call.

The back key is handled with `evaluateJavascript()` to read the return value. If the MPEG-H Browser UI returns `"false"` (nothing left to close), the back press is passed up to the activity. All other D-pad keys use `webView.evaluateJavascript("performKeyAction(...);", null))`.

For the full key-to-action mapping see `PlayerMpeghWebViewFragment.java`:
`// region MPEG-H Browser UI: key event`

# Links

Additional information:
- [MPEG-H Browser UI][]
- [MPEG-H Browser UI build process][]
- [App Integration][]
- [WL App Demo][]

# Attributions

Android is a trademark of Google LLC.<br>
[AndroidX Media3](https://github.com/androidx/media) ExoPlayer is licensed under [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).

[MPEG-H Browser UI]: https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui
[MPEG-H Browser UI build process]: https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/wiki#build-process-instructions
[App Integration]: https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/wiki/App-Integration
[WL App Demo]: https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/wiki/WL-App-Demo
