[简体中文](README.md) | **English**

# MicroDuck Phone Console · console-apk

This packs the desktop console [`firmware/console`](../firmware/console) into an Android APK. The phone runs the Python console itself (port 8090) and a WebView opens the management page. A second page is a Bluetooth HID gamepad that presents the phone as a GameSir-Nova 2 Lite for the duck to pair with.

## How It Relates to the Desktop Console

| Part | Source |
| --- | --- |
| Management page (calibration, BoBo keywords / amplitude, firmware, web gamepad and so on) | `firmware/console`, packed into `console-runtime.zip` at build time |
| Bluetooth physical-gamepad page | `lib/pad_page.dart` plus HID reports |
| Network UDP gamepad page | `lib/net_pad_page.dart`, official DKPD protocol, through `netpadd` on the duck |
| LAN scan for SSH | `lib/lan_scan.dart` (same strategy as `firmware/console/lan_scan.py`) |

**Rebuild the APK after updating the desktop console** and it carries the latest console. The management page currently matches the web page:

- The sidebar text reads **基于 pollen-robotics 0.15.1修改** ("modified from pollen-robotics 0.15.1"). The phone's top bar shows it too, because a narrow screen hides the web sidebar.
- Four mutually exclusive green buttons in the top bar: **Hardware test / Servo numbering / Debug / Run**
- The **Talk** button on the gamepad page still sends R3. The duck beeps twice when the call connects; press again to return to standby.

## Build

```bash
cd 03-DuckCode/microduck-hd1910/console-apk
flutter pub get
flutter build apk
```

The Gradle task `packConsole` zips `../firmware/console` before the assets are merged. The path is relative to `console-apk/android`.

## Usage

1. Open the app and go to "管理" (Manage). Wait for the on-phone console to start (`http://127.0.0.1:8090`).
2. You can scan the LAN to fill in `radxa@IP`, then connect to the duck over SSH.
3. On the "蓝牙" (Bluetooth) page, turn Bluetooth on and keep the app in the foreground. In the console, tick first-time pairing under "手柄修复" (Gamepad repair). The phone should appear as **GameSir-Nova 2 Lite**.
4. On the "网上" (Network) page, enter the duck's IP (it can be scanned). First turn on `netpad.enabled` on the duck and run `sudo systemctl restart padd netpadd`, then press Start. This page and the Bluetooth gamepad cannot run at the same time.
5. The **Talk** button sends R3. The duck must have `[bobo]` configured and `xiaozhi-bobotd` running.

The expert-mode switch and the settings gear act on `#bobo-expert` and `#settings-button` inside the WebView.
