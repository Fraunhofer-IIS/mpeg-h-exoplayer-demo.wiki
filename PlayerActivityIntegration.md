# PlayerActivity integration

`PlayerActivity` coordinates the [MPEG-H Codec Parameters](MpeghCodecParameters) and the [MPEG-H Browser UI](MpeghBrowserUI). The sections below cover the layout changes, fragment wiring, activity callbacks and MPEG-H track detection on the `PlayerActivity` side.

## Layout setup

Two layout changes are required.

The original `FrameLayout` root is replaced with a `ConstraintLayout`. The `PlayerMpeghWebViewFragment` is declared directly in XML and constrained to sit below the top panel, covering the rest of the screen:

```sh
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:keepScreenOn="true">

  ...

  <!-- MPEG-H Browser UI overlay -->
  <androidx.fragment.app.FragmentContainerView
    android:id="@+id/mpegh_webview_fragment"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    app:layout_constraintTop_toBottomOf="@+id/top_panel"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"/>

</androidx.constraintlayout.widget.ConstraintLayout>
```

An overlay button is added inside the top panel to open and close the Browser UI:

```sh
<Button android:id="@+id/open_mpegh_extension_overlay_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:enabled="false"/>
```

The button starts with `GONE` visibility and `enabled="false"`. It becomes visible and enabled only when the current content contains an MPEG-H track (see [MPEG-H track detection](#mpeg-h-track-detection)). The button label `"<<H>>"` and the click listener are set in code inside `initializeMpeghUi()`.

## Fragment initialization

`initializeMpeghUi()` runs during `PlayerActivity` setup. It finds the button and fragment by ID, sets the button label and click listener, registers the `MpeghUiCommandListener`, hides the fragment on startup and loads user preferences:

```sh
/**
 * Initializes the MPEG-H UI
 */
private void initializeMpeghUi() {

    openMpeghExtensionOverlayButton = findViewById(R.id.open_mpegh_extension_overlay_button);
    openMpeghExtensionOverlayButton.setText(R.string.mpegh_button_text);
    openMpeghExtensionOverlayButton.setOnClickListener(this);

    fragmentManager = getSupportFragmentManager();
    // R.id.mpegh_webview_fragment is a FragmentContainerView, not a legacy <fragment> tag, so the
    // fragment has to be added programmatically. findFragmentById() finds the instance
    // FragmentManager already restored across an activity recreation; it is null the first time.
    mpeghWebViewFragment =
        (PlayerMpeghWebViewFragment) fragmentManager.findFragmentById(R.id.mpegh_webview_fragment);
    if (mpeghWebViewFragment == null) {
      mpeghWebViewFragment = new PlayerMpeghWebViewFragment();
      // commitNow() so the fragment is fully attached and usable by the code below immediately,
      // rather than only after the next main-looper pass. If R.id.mpegh_webview_fragment is not
      // present in the inflated layout (e.g. setContentView() overridden by a subclass with a
      // different layout), this throws a clear IllegalArgumentException naming the missing view
      // id, rather than leaving a NullPointerException for the next line to surface.
      fragmentManager
          .beginTransaction()
          .add(R.id.mpegh_webview_fragment, mpeghWebViewFragment)
          .commitNow();
    }
    mpeghWebViewFragment.setMpeghUiCommandListener(this);

    // Intercepts the system back action to hide the overlay instead of leaving the activity,
    // while it is visible. Starts disabled to match the overlays initial hidden state below;
    // showMpeghWebViewOverlay()/hideMpeghWebViewOverlay() keep it in sync from then on.
    hideMpeghWebViewOverlayOnBackPressedCallback =
        new OnBackPressedCallback(/* enabled= */ false) {
          @Override
          public void handleOnBackPressed() {
            hideMpeghWebViewOverlay();
          }
        };
    getOnBackPressedDispatcher().addCallback(this, hideMpeghWebViewOverlayOnBackPressedCallback);

    FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
    fragmentTransaction.hide(mpeghWebViewFragment);
    fragmentTransaction.commit();

    MpeghPlaybackSettings.loadFromPreferences(this);
}
```

`processOsdConfig()` is the bridge from the codec parameter change listener to the fragment. It is called on the UI thread when `CODEC_PARAM_MPEGH_UI_CONFIG` delivers a new AudioSceneConfig (see [MPEG-H Codec Parameters](MpeghCodecParameters)):

```sh
/**
 * Processes the OSD config.
 *
 * @param osdConfig String value containing the OSD in XML format
 */
private void processOsdConfig(String osdConfig) {
    if (mpeghWebViewFragment != null) {
      mpeghWebViewFragment.processOsdConfig(osdConfig);
    }
}
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: fragment setup`

## Activity callbacks

Following functions in `PlayerActivity` are necessary for the MPEG-H Browser UI lifecycle.

`showMpeghWebViewOverlay()` for showing the fragment and `hideMpeghWebViewOverlay()` for hiding the fragment instead of finishing the activity when the Browser UI is open:

```sh
  /**
   * Shows the MPEG-H WebView overlay and hides the player controls.
   */
  private void showMpeghWebViewOverlay() {
    FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
    fragmentTransaction.show(mpeghWebViewFragment);
    fragmentTransaction.commit();
    hideMpeghWebViewOverlayOnBackPressedCallback.setEnabled(true);
    playerController.hide();
  }

  /**
   * Hides the MPEG-H WebView overlay.
   */
  private void hideMpeghWebViewOverlay() {
    FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
    fragmentTransaction.hide(mpeghWebViewFragment);
    fragmentTransaction.commit();
    hideMpeghWebViewOverlayOnBackPressedCallback.setEnabled(false);
  }
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: fragment setup`

`dispatchKeyEvent()` passes D-pad key events to the fragment first. If the fragment handles the event it is consumed; otherwise it falls through to the player view:

```sh
@Override
public boolean dispatchKeyEvent(KeyEvent event) {
    if (mpeghWebViewFragment != null && mpeghWebViewFragment.isVisible()) {
      boolean handled = mpeghWebViewFragment.dispatchKeyEvent(event);
      if (handled) {
        return true;
      }
    }
    return playerView.dispatchKeyEvent(event) || super.dispatchKeyEvent(event);
}
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: key event forwarding`

`onVisibilityChanged()` hides the player controls immediately when the Browser UI is visible, so the two UIs do not overlap:

```sh
@Override
public void onVisibilityChanged(int visibility) {
    if (mpeghWebViewFragment != null && mpeghWebViewFragment.isVisible()) {
      playerController.hideImmediately();
    } else {
      debugRootView.setVisibility(visibility);
    }
}
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: player controller visibility`

## MPEG-H Browser UI overlay button

The `onClick()` handler shows or hides the fragment and hides the player controls when the Browser UI opens:

```sh
else if (view == openMpeghExtensionOverlayButton) {
  if (mpeghWebViewFragment != null) {
    if (mpeghWebViewFragment.isVisible()) {
      hideMpeghWebViewOverlay();
    } else {
      showMpeghWebViewOverlay();
    }
  }
}
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: overlay button click event`

`updateButtonVisibility()` keeps the button enabled only when a player is active and the current content is MPEG-H:

```sh
openMpeghExtensionOverlayButton.setEnabled(player != null && isMpegh);
```


## MPEG-H track detection

`onTracksChanged()` in `PlayerEventListener` scans the current track groups for an MPEG-H audio track. It checks the `sampleMimeType` against `AUDIO_MPEGH_MHM1` and `AUDIO_MPEGH_MHA1`. The resulting `isMpegh` flag drives both the button visibility and its enabled state:

```sh
// check if the selected tracks contains an MPEG-H track
isMpegh = false;
trackGroupsLoop:
for (int i = 0; i < tracks.getGroups().size(); i++) {
  Tracks.Group g = tracks.getGroups().get(i);
  for (int k = 0; k < g.length; k++) {
    Format f = g.getTrackFormat(k);
    String mimeType = f.sampleMimeType;
    if (g.isTrackSelected(k)
        && mimeType != null
        && (mimeType.equals(MimeTypes.AUDIO_MPEGH_MHM1)
        || mimeType.equals(MimeTypes.AUDIO_MPEGH_MHA1))) {
      isMpegh = true;
      break trackGroupsLoop;
    }
  }
}

// adjust the visibility of the MPEG-H overlay and button
if (isMpegh) {
  openMpeghExtensionOverlayButton.setVisibility(View.VISIBLE);
} else {
  openMpeghExtensionOverlayButton.setVisibility(View.GONE);
}

updateButtonVisibility();
```

For the full implementation see `PlayerActivity.java`:
`// region MPEG-H Browser UI: track detection`

# Links

Additional information:
- [MPEG-H Codec Parameters](MpeghCodecParameters)
- [MPEG-H Browser UI](MpeghBrowserUI)

# Attributions

Android is a trademark of Google LLC.<br>
[AndroidX Media3](https://github.com/androidx/media) ExoPlayer is licensed under [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).
