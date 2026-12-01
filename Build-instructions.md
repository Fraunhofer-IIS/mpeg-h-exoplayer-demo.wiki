# Prerequisites

- [Android Studio](https://developer.android.com/studio) (latest stable release)
- [AndroidX Media3](https://github.com/androidx/media) source checkout,
  tag **1.11.1** or later
- Android SDK and NDK as required by the Media3 build configuration

# Build

The demo module is designed to be built as part of the Media3 source tree.

1. **Checkout Media3**

   ```sh
   git clone https://github.com/androidx/media.git
   cd media
   git checkout 1.11.1
   ```
   
2. **Checkout MPEG-H Decoder**

   Please follow the build instructions at https://github.com/androidx/media/blob/release/libraries/decoder_mpegh/README.md for the Checkout of MPEG-H Decoder.

   NOTE: As [AndroidX Media](https://github.com/androidx/media) doesn't yet use the latest version of the [Fraunhofer IIS MPEG-H Decoder](https://github.com/Fraunhofer-IIS/mpeghdec), please make sure to checkout r4.0.0:
   ```sh
   cd libraries/decoder_mpegh/src/main/jni && \
   git clone https://github.com/Fraunhofer-IIS/mpeghdec.git \
        --branch r4.0.0 \
        --depth=1 \
        libmpegh
   ```

3. **Add this demo module**

   Clone this repository into the `demos/` directory of your local Media3 copy:

   ```sh
   cd demos
   git clone https://github.com/Fraunhofer-IIS/mpeg-h-exoplayer-demo.git mpegh
   ```

4. **Register the module**

   Add the following line to `<media3>/build-logic-settings/src/main/kotlin/androidx/media3/buildlogic/Media3Modules.kt` alongside the existing `Media3Module` statements for other demo modules.

   ```groovy
   "demo-mpegh" to Media3Module("demos/mpegh", includeInCompositeBuild = false),
   ```

5. **Build and deploy**

   Open the Media3 project root in Android Studio, select the `:demo-mpegh` run configuration, sync Gradle files and deploy to a connected Android device or emulator.

# Test

MPEG-H Audio can be tested within [AndroidX Media3](https://github.com/androidx/media) ExoPlayer **demo-mpegh** by playing back the MediaItem **"MPEG-H HD (MP4, H265)"** that is located in the group **"Progressive"**.

![demo_mpegh_test](img_demo_mpegh_test.png)

# Links

- [AndroidX Media3](https://github.com/androidx/media)
- [decoder_mpegh README][]

# Attributions

Android is a trademark of Google LLC.<br>
[AndroidX Media3](https://github.com/androidx/media) ExoPlayer is licensed under
[Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).

[decoder_mpegh README]: https://github.com/androidx/media/blob/release/libraries/decoder_mpegh/README.md
