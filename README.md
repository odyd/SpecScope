# SpecScope — Advanced Android Hardware Monitor & System Control Utility

**SpecScope** is a modern Android application built with Kotlin and Jetpack Compose (Material 3) in the style of CPU-Z and DevCheck. It reads detailed hardware and software specifications directly from Android SDK APIs and Linux kernel interfaces (`/proc`, `/sys`), and unlocks CPU frequency control (**Overclock / Underclock**) when root access is detected.

## Key Features

- **Bottom Navigation Dock (8 Tabs — No Top TabBar):**
  1. **System:** Android version, API level, security patch, kernel version, root status, SELinux status, Build ID, Java VM, and live system uptime.
  2. **Device:** **Dynamic brand logo** based on `Build.MANUFACTURER` (Samsung, Xiaomi/Redmi/POCO, vivo/iQOO, OnePlus, OPPO, Google, Huawei/Honor, realme, ASUS, Sony, Motorola, Nothing + generic fallback), resolution, DPI, refresh rate (Hz), HDR support, and hardware features.
  3. **CPU:** **Dynamic SoC logo** (Qualcomm Snapdragon, MediaTek Dimensity/Helio, Samsung Exynos, Google Tensor, HiSilicon Kirin + generic ARM icon), live per-core MHz frequencies, real-time load chart, temperature, GPU info (EGL OpenGL ES + Vulkan), and a **Root CPU Overclock / Frequency Control** panel (`scaling_available_frequencies`, Min/Max MHz sliders, governor selector, Apply / Reset).
  4. **RAM:** Live memory gauge, real-time RAM usage chart, Buffers/Cached/Active breakdown, ZRAM/Swap status, and storage partitions.
  5. **Battery:** Health, voltage (mV/V), temperature, real-time charge/discharge current (mA), power (W), technology, design capacity, and live current chart.
  6. **Sensors:** Complete device sensor list with search & category filters, plus an **Interactive "Test" Sheet** for every sensor (live X/Y/Z charts, color-reactive proximity zone, 3D tilt indicator for gyroscope/accelerometer, lux glow meter for light sensor, and compass for magnetometer).
  7. **Camera:** Front/rear lenses, megapixels, aperture, focal length, sensor & pixel size, RAW DNG / OIS / EIS support, and expandable photo/video/RAW resolution lists.
  8. **Settings:** **4 persistent themes** saved via Jetpack DataStore (**Light** – Sky Blue default, **Dark** – Electric Sky Blue, **Ocean**, **Aurora**), temperature unit (`°C`/`°F`), and live refresh interval (`0.5–5s`).

## Architecture & Tech Stack

- **Language & UI:** Kotlin 2.0, Jetpack Compose, Material 3
- **Architecture:** MVVM + Clean Architecture (`domain` / `data` / `ui` / `di`)
- **Persistence:** Jetpack DataStore Preferences
- **Root Access:** `libsu` (`com.github.topjohnwu.libsu:core:6.0.0`) + safe `su -c` shell fallback
- **Stability & Compatibility:** Defensive `try-catch` blocks and safe fallbacks for emulators and SELinux-restricted sysfs/proc paths

## Building & Running

1. Open the project in **Android Studio Ladybug (2024.2+)** or newer.
2. Wait for Gradle Sync (`Sync Now`) to complete (`compileSdk = 36`, `targetSdk = 35`, `minSdk = 26`, JDK 17).
3. Select a physical Android device or emulator and click **Run** (`app`).
4. To run unit tests from the terminal, execute:
   ```bash
   ./gradlew testDebugUnitTest
   ```

> **Note:** The CPU Overclock panel only writes to `scaling_min_freq` and `scaling_max_freq` on rooted devices (Magisk / KernelSU / APatch). On non-rooted devices, the card remains locked with an informational notice.
