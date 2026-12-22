# RX100: automatic GPS acceleration tester By Sh4bbu
Test only on a closed, private road, and do not look at the screen while riding.

Kotlin, native Android views, package `com.rx100.speed`, Android 8.0+.
Presets: 0-40, 0-50, 0-60, 0-100 km/h.

## Get the APK using only your phone


 Open the repository's Releases page and download `RX100-release.apk`.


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


