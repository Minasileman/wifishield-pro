# WiFi Shield Pro

Android Wi-Fi security analysis app. Kotlin, Jetpack Compose, Room. Arabic-first (RTL) with English.

Defensive only: the app reports what Android itself exposes about the network the phone is
connected to. It contains no PIN guessing, no password cracking, no deauthentication, no
handshake capture, no exploitation, and it never asks for root.

## Build

Requirements: JDK 17, Android SDK platform 34, build-tools 34.0.0, Gradle 8.7.

    export JAVA_HOME=/path/to/jdk-17
    export ANDROID_HOME=/path/to/android-sdk
    echo "sdk.dir=$ANDROID_HOME" > local.properties
    gradle assembleDebug     # debug APK
    gradle assembleRelease   # signed release APK (keystore/wifishield.jks)

Output: app/build/outputs/apk/release/app-release.apk

## Modules and the API behind each

| Module | Source of data |
| --- | --- |
| Dashboard | ConnectivityManager, WifiManager.connectionInfo, LinkProperties, Room |
| Wi-Fi scanner | WifiManager.startScan() + getScanResults(), ScanResult |
| Signal analyzer | WifiInfo.rssi sampled every second |
| Security analyzer | ScanResult.capabilities parsed to WPA3/WPA2/WPA/WEP/OWE/Enterprise |
| WPS check | the WPS flag in ScanResult.capabilities only |
| Speed test | HTTP against speed.cloudflare.com (__down / __up) |
| Device discovery | LinkProperties subnet + TCP connect to well-known ports on the connected LAN |
| Pentest lab | the same LAN discovery + risk explanation + a text-only training scenario |
| Router audit | gateway ports 80/443/23/7547, DNS servers |
| Password recovery | WifiManager.configuredNetworks (usually empty on modern Android) + guidance |
| Password strength | local analysis, nothing leaves the device |
| Reports | Room + android.graphics.pdf.PdfDocument + FileProvider |

## Android limits handled in the UI

- Saved Wi-Fi passwords are not readable by apps without root; the screen explains this.
- WPS state is only available when the router advertises it in scan capabilities.
- Other devices' MAC addresses are hidden from apps.
- ICMP ping is unavailable, so reachability uses TCP connect.
- Wi-Fi scan results need the location permission (Android 12 and below) or the nearby-devices
  permission (Android 13+), and system location services must be on.

## Screenshots

Rendered from the real Compose screens with Robolectric native graphics:

    gradle :app:testDebugUnitTest --tests '*ScreenshotTest*'

PNGs land in /workspace/shots.
