# RX100: automatic GPS acceleration tester

Kotlin, native Android views, package `com.rx100.speed`, Android 8.0+.
Presets: 0-40, 0-50, 0-60, 0-100 km/h.

## Get the APK using only your phone

1. Sign in at github.com in your browser. Create a new repository (Private is best), and tick "Add a README".
2. In the repository: Add file > Upload files. Choose `RX100-project.zip` (do not unzip it) and commit.
3. Add file > Create new file. As the name type exactly `.github/workflows/build-apk.yml`.
   Paste the whole contents of `build-apk.yml` and commit.
4. Open the Actions tab. "Build RX100 APK" starts by itself; wait for a green tick.
5. Open the repository's Releases page and download `RX100-release.apk`.

If the build shows a red cross, open the failed step, copy the lines that start with `e:` or
`What went wrong`, and send them to whoever is fixing the project.

## Or build on a computer

Open the `RX100` folder in Android Studio, then Build > Build APK(s). Or run `./gradlew assembleRelease`
(JDK 17+ and the Android SDK needed). Output: `app/build/outputs/apk/`.

## Install

1. Tap the downloaded APK.
2. If Android blocks it, tap Settings and allow your browser to "Install unknown apps", then go back.
3. Tap Install, open RX100 and allow **Precise** location.

## Use

1. Mount the phone firmly and go outdoors. Wait for "GPS GOOD".
2. Select a preset and stay still for 3 seconds until "ARMED".
3. Accelerate. Timing starts and stops by itself.
4. Stop for 3 seconds to rearm.

The app must stay open and on screen. There is no background testing.

## How timing works

- Speed comes only from GPS. Stationary means under about 3 km/h.
- A launch needs two agreeing GPS readings (above 5.4 km/h, then above 9 km/h).
- The start instant comes from the motion sensor when it saw a clear push, otherwise the GPS
  speed line is extended back to zero.
- The finish time is interpolated between the two readings around the target, then confirmed
  by the next reading.
- A run is cancelled on weak or lost GPS, stopping, slowing by about 11 km/h, or after 90 s.

Many phones deliver GPS only once per second, so expect differences of a few tenths of a second
compared with dedicated timing equipment. This is not a certified timer.

Test only on a closed course or private road, and do not look at the screen while riding.

## Note on the signing key

`rx100.keystore` (password in `app/build.gradle.kts`) exists so your updates install over each other.
It is for personal sideloading only.
