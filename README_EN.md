# Awesome Edition

Two products for Android development and testing: the **LocationSpoofer** Android client and the **AwesomeDroid** desktop emulator.

[简体中文](README.md) · [Downloads and releases](https://github.com/HuangZhuoRui/LocationSpoofer/releases/latest) · [Apply for test access](https://apply.awesomeedition.com/) · [Telegram community](https://t.me/+GYuDlpQLzRc3OTc1)

## Downloads

### Android client · LocationSpoofer

| Edition | Architecture | Installer |
| --- | --- | --- |
| Global | 32-bit ARM | [Download ARM32 APK](https://github.com/HuangZhuoRui/LocationSpoofer/releases/download/v3.3.0/LocationSpoofer-v3.3.0-global-32bit-armeabi-v7a.apk) |
| Global | 64-bit ARM | [Download ARM64 APK](https://github.com/HuangZhuoRui/LocationSpoofer/releases/download/v3.3.0/LocationSpoofer-v3.3.0-global-64bit-arm64-v8a.apk) |

### Desktop emulator · AwesomeDroid

| Platform | Architecture | Installer |
| --- | --- | --- |
| Windows | x64 (x86_64) | [Download AwesomeDroid 1.0.1](https://github.com/HuangZhuoRui/LocationSpoofer/releases/download/v3.3.0/AwesomeDroid-1.0.1-Windows-x64-Setup.exe) |
| macOS | ARM64 (Apple Silicon) | [Download AwesomeDroid 1.0.1](https://github.com/HuangZhuoRui/LocationSpoofer/releases/download/v3.3.0/AwesomeDroid-1.0.1-macOS-arm64.dmg) |

## Android client: LocationSpoofer

LocationSpoofer provides location, route, and device-environment testing on Android devices with the owner's authorization. Only the global scheme is maintained. Compatibility depends on the system, Root solution, and framework.

### Getting started

1. Complete the startup Root, module, and runtime permission checks and language setup, then register or sign in through the client (email is optional during registration).
2. Open the test-package application page, select the applications to test, and describe your purpose. Multiple applications can share one purpose statement. The [application website](https://apply.awesomeedition.com/) is also available.
3. Each account can have at most **10 approved or pending package names**. Applications will be reviewed as soon as possible; status and review results are available in the client.
4. After approval, select which approved applications should receive simulated data. Registered package names can be removed to free up slots.

### Features and access

- **Maps and search:** approved accounts on eligible phones can use OSM maps and place search for free; OSM maps automatically switch to dark tiles in dark mode. AMap roadmap, satellite imagery, and place search require an active membership. ARM-translating emulators (such as MuMu) with the ARM64 APK and an active membership can also use AMap maps and search. A privacy notice and consent prompt are shown before first use.
- **Location and routes:** map selection, favorites, fixed-location simulation, route simulation, physical route recording, freehand drawing, and route import. Looping routes connect the end back to the start and repeat in the original direction, with smooth turns.
- **Environment data:** locally collected WiFi and cell data can be used for local simulation. Cloud WiFi and cell datasets require an active membership.
- **Applications and membership:** approved packages remain approved after membership expires. Users can still sign in, check for updates, and renew; eligible phone accounts retain access to free features.
- **Device restrictions:** emulators and devices using unverified direct login still require an active membership for maps, simulation, and related features; rooted ARM physical phones with unavailable TEE can still verify via physical bus checks. Check the client for the device's current status.

Map, sensor, and other system capabilities depend on the actual device environment. Online maps and search require a network connection.

### Installation and updates

Choose ARM64 for 64-bit Android devices, or ARM32 for supported 32-bit devices. The global scheme requires compatible Root and framework support; follow the client's recommended scope settings.

Install updates over the existing application without clearing data, then restart the device to load the module. Older non-global clients retain a compatible update path and migrate to the global implementation. Starting from **3.1.8**, the Android client includes built-in in-app differential updates so future upgrades prefer smaller delta patches verified and reconstructed locally, falling back to full APK downloads when upgrading from older releases or when no patch is available. The update page displays the latest release notes and offers downloads when a newer version is available. Users already on the latest version can continue checking for updates.

## Desktop emulator: AwesomeDroid

AwesomeDroid is a separate Android development and testing emulator with an accompanying Android 17 system and tools for application installation, debugging, on-demand Root toggle, system-level network capture, full hardware simulation, and location/environment testing.

**1.0.1** is now available as complete installers for both **Windows x64** and **macOS ARM64 (Apple Silicon)**, bundling the client, Emulator, ADB, and full Android 17 system image with no separate image download required.

1. **Windows:** download and run `AwesomeDroid-1.0.1-Windows-x64-Setup.exe`, then follow the prompts. Missing WebView2 or VC++ runtimes are installed automatically.
2. **macOS:** download and open `AwesomeDroid-1.0.1-macOS-arm64.dmg`, then drag `AwesomeDroid.app` into `Applications`.
3. Launch the client and follow the sign-in or registration prompts. Feature access follows the account's entitlements.

Device and application data are stored separately; installation and updates do not intentionally clear that directory. Once signed in and ready, the client checks for updates automatically. New-version prompts show the version and release notes; downloads and installation require confirmation.

## Safety, permitted use, and disclaimer

This project is intended for development, debugging, and testing of applications you own or are explicitly authorized to test. Simulated output does not represent actual location, physical activity, or wireless surroundings and must not be used as evidence of attendance, work, or athletic performance.

Provide accurate package names and purposes when applying. **Applications involving package names or intended uses suspected of fraud will be rejected.** If an approved application is later found to involve such concerns, its test access will be revoked. Users are responsible for ensuring their use is lawful and for their use of the project and test data; this project does not support or authorize fraud or other unlawful uses.

Root access and system-level interfaces can affect stability and data security. Use devices you are authorized to operate and back up important data. Maps and third-party services are subject to their respective terms and licenses; retain applicable source attribution.

Relevant features may process account information, device identifiers, and test data selected by the user. Do not post passwords, access tokens, private keys, or personal location histories in issue reports.

## License and third-party components

This repository serves as the official release, documentation, and issue-tracking portal for **LocationSpoofer** and **AwesomeDroid**. Current releases of both LocationSpoofer and AwesomeDroid are proprietary, closed-source software governed by the terms in [LICENSE](LICENSE) and are no longer licensed under GNU GPL (earlier open-source releases remain subject to the license terms originally accompanying them). Third-party components and services retain their own copyrights and license terms.

Copyright © 2026 AwesomeEdition.com
