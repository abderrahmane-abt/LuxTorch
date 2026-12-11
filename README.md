<div align="center">
  <img src="./assets/logo.png" alt="LuxTorch Logo" width="112" />
  <h1>LuxTorch</h1>
  <p><strong>Smart Ambient-Light Android Flashlight with Proximity Pocket Protection</strong></p>

  <p>
    <strong>English</strong> ·
    <a href="./README.ar.md">العربية</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
    <img src="https://img.shields.io/badge/Android_Sensor_API-0F172A?style=for-the-badge" alt="Android Sensor API" />
    <img src="https://img.shields.io/badge/Min_SDK_28-1E293B?style=for-the-badge" alt="Min SDK 28" />
  </p>
</div>

---

## Screenshots

<p align="center">
  <img src="./assets/1.jpeg" width="170" alt="LuxTorch Screenshot 1" />
  <img src="./assets/2.jpeg" width="170" alt="LuxTorch Screenshot 2" />
  <img src="./assets/3.jpeg" width="170" alt="LuxTorch Screenshot 3" />
</p>

---

## Overview

**LuxTorch** is an intelligent Android flashlight utility driven by hardware sensors. Using the device's ambient light sensor (`Sensor.TYPE_LIGHT`), it monitors surrounding illumination in real time (measured in **lux**) and automatically switches the LED torch on when darkness falls below your chosen threshold — while pairing with the proximity sensor (`Sensor.TYPE_PROXIMITY`) to keep the flash off inside pockets or bags.

---

## Key Features

- **Smart Auto Mode:** Automatically activates or turns off the LED flashlight based on live ambient light readings.
- **Adjustable Lux Threshold:** Real-time sensitivity slider to configure exact darkness activation levels.
- **Pocket-Safe Proximity Guard:** Detects when the screen is covered or inside a pocket/bag to prevent accidental illumination and battery drain.
- **Manual Override:** One-tap manual flashlight toggle when Auto Mode is switched off.
- **Live Lux Meter:** Displays real-time ambient light measurements directly on the dashboard.
- **Glassmorphism UI:** Clean card-based interface with smooth visual feedback.
- **Battery-Aware Lifecycle:** Properly registers sensor listeners in `onResume()` and unregisters them in `onPause()`.

---

## How It Works

1. **Ambient Light Monitoring:** Streams continuous lux readings from `Sensor.TYPE_LIGHT`.
2. **Proximity Check:** Reads `Sensor.TYPE_PROXIMITY` to verify the device is uncovered (`!isNear`).
3. **Torch Evaluation:** In Auto Mode, if `currentLux < luxThreshold` and `!isNear`, `CameraManager.setTorchMode()` enables the LED flash; otherwise it switches it off immediately.

---

## Getting Started

### Install from Releases
1. Download the latest APK from [Releases](https://github.com/abderrahmane-abt/LuxTorch/releases).
2. Install on your Android device (Android 9.0 / API 28+).
3. Grant **Camera Permission** when prompted (required for LED flash control).

### Build from Source
```bash
git clone https://github.com/abderrahmane-abt/LuxTorch.git
cd LuxTorch
./gradlew assembleDebug
```

---

## Project Structure

```text
LuxTorch/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── ic_launcher-playstore.png
│       ├── java/com/moorixlabs/luxtorch/
│       │   └── MainActivity.java       # SensorEventListener, lux logic & CameraManager torch control
│       └── res/                        # XML layouts, glass card drawables & themes
├── assets/                             # Logo and screenshots
├── build.gradle.kts
├── settings.gradle.kts
└── LICENSE
```

---

## Technical Details

- **Language & SDK:** Java 11 · `minSdk 28` · `compileSdk / targetSdk 36`
- **Architecture:** Single-Activity (`MainActivity`) implementing `SensorEventListener`
- **Core APIs:** `SensorManager` (`TYPE_LIGHT`, `TYPE_PROXIMITY`), `CameraManager.setTorchMode`
- **Permissions:** `android.permission.CAMERA`

---

## License

Distributed under the **MIT License** — see [`LICENSE`](./LICENSE).
