# EVA: A Wearable Gym Form-Correction System

A compression shirt that measures muscle activation (EMG) and arm movement (IMU) while you lift, paired with a mobile app that counts reps and flags form problems.

EVA was a University of Waterloo Mechatronics Engineering capstone project (MTE 481 Final Year Design Project, Sep 2025 – Apr 2026).

## Overview

More and more people do resistance training, and most of them have no reliable guidance on form. Poor form leads to injury and wastes training effort. EVA puts the sensors in the shirt. Four surface-EMG channels sit over the pecs and triceps, and two 9-DoF IMUs track the left and right arms. An ESP32-S3 filters the signals on the shirt and streams them over Bluetooth Low Energy to a React Native app. The app calibrates to the user, counts reps from muscle activation, and reports fatigue and shoulder flare for each set. Right now the app supports one exercise, the bench press.

## Features

- **Synchronized EMG and IMU streaming.** The shirt reads 4 EMG channels (left/right tricep, left/right pec) and 2 ICM-20948 IMUs into one 36-byte packet at about 100 Hz.
- **On-device EMG conditioning.** For each channel the firmware removes DC drift (100-sample moving baseline), full-wave rectifies, and smooths the result into an envelope (20-sample moving average).
- **On-device orientation.** Roll and pitch come from the accelerometer. Yaw comes from the magnetometer with tilt compensation. All three are sent in fixed-point centidegrees.
- **MVC calibration.** For each exercise and EMG channel, the app takes a 2 s rest baseline, counts down 3-2-1, then records a 5 s maximal push. MVC is the peak 1-second sliding-window RMS minus the baseline RMS. EMG is then shown as % MVC.
- **Live rep counting.** Each set starts with a 2 s per-channel baseline offset. After that, a Schmitt trigger runs on the smoothed, calibrated EMG channel (rising edge at 15% MVC, falling edge at 10% MVC). It logs each rep's start, end, peak and mean EMG.
- **Shoulder flare detection.** The app smooths left-arm yaw (10-sample moving average, then EMA with α = 0.25) and takes the mean of the first 3 s as a baseline. A set is flagged when yaw deviates more than 45° from that baseline.
- **Set analytics.** Each set shows duration, rep count, average rep time, average rest time, average and peak EMG (% MVC), and a fatigue index (drop in peak EMG from the first rep to the last, colour-coded at 20% and 40%). It also charts EMG and IMU roll/pitch/yaw for the left and right sides.
- **Offline-first storage.** Every sample, set, rep and calibration is written to on-device SQLite.

## System architecture

```mermaid
flowchart LR
    subgraph Shirt["Compression shirt"]
        EMG["4x EMG channels<br/>L/R tricep, L/R pec"]
        IMU["2x ICM-20948 9-DoF IMU<br/>I2C 0x69 (L) / 0x68 (R)"]
        MCU["ESP32-S3 firmware<br/>EMG envelope + orientation<br/>36-byte packet @ ~100 Hz"]
        EMG -->|ADC| MCU
        IMU -->|I2C 400 kHz| MCU
    end

    subgraph Phone["React Native app (Expo)"]
        BLE["react-native-ble-plx<br/>batches packets every 1 s"]
        Parse["parsePacket()<br/>little-endian decode"]
        Logic["MVC calibration<br/>Schmitt-trigger rep counter<br/>flare + fatigue analysis"]
        DB[("expo-sqlite<br/>sessions / sets / samples / reps / calibrations")]
        UI["Session, history and<br/>set analytics screens"]
        BLE --> Parse --> Logic --> DB --> UI
    end

    MCU -->|"BLE notify<br/>Nordic UART Service"| BLE
    SB[("Supabase<br/>legacy read path")] -.-> UI
```

**Hardware.** The firmware targets an `esp32-s3-devkitc-1` board. Two SparkFun ICM-20948 breakouts share one I2C bus (SDA GPIO 8, SCL GPIO 9). The left IMU has AD0 high (0x69) and the right has AD0 low (0x68). The four EMG channels go to ADC pins: GPIO 4 (left tricep), GPIO 5 (left pec), GPIO 10 (right tricep) and GPIO 7 (right pec). The firmware retries the left IMU until it initializes. The right IMU is optional, and the firmware skips it if it isn't found.

**Firmware** (`Firmware/`, C++ / Arduino on PlatformIO). Each loop iteration timestamps the sample with `millis()`, conditions the 4 EMG channels, and reads both IMUs (`getAGMT`). It then packs everything into a `__attribute__((packed))` struct, `WorkoutDataPacket_t`, and sends it as a BLE notification. The loop then waits 10 ms, for a nominal ~100 Hz rate. The firmware uses fixed-point to fit the packet into 36 bytes:

| Bytes | Field | Encoding |
|---|---|---|
| 0–3 | `timestamp_ms` | `uint32` |
| 4–11 | EMG L-tricep, L-pec, R-tricep, R-pec | `int16`, envelope in V × 1000 |
| 12–23 | Left IMU accel x/y/z, roll/pitch/yaw | `int16`, mg and centidegrees (× 100) |
| 24–35 | Right IMU accel x/y/z, roll/pitch/yaw | `int16`, mg and centidegrees (× 100) |

**Transport.** The link is BLE GATT using Nordic UART Service UUIDs (`6E400001-…`). Packets go out on the TX characteristic (`6E400003-…`, notify). An RX characteristic (`6E400002-…`, write) is set up as an optional control channel, but right now it only prints what it receives. The device advertises as `ESP32_WORKOUT`, and the app filters its 10 s scan on that name. After a disconnect the firmware restarts advertising.

**App** (`apps/mobile_app/`, TypeScript, Expo Router). The `useBle` hook subscribes to every notifiable characteristic and decodes the base64 payloads into byte arrays. It buffers packets and flushes them to the active screen in 1-second batches. `parsePacket()` in `app/sqlite/bleDb.ts` mirrors the C struct with a little-endian `DataView` and undoes the fixed-point scaling. The session flow is: pick exercise → calibrate MVC → record sets → review. All of it runs locally against SQLite (WAL mode, indexed by set and time). Authentication is currently stubbed to a single local user (`app/context/AuthContext.tsx`). The session and set screens can still read older data from Supabase tables (`sets`, `emg_samples`, `imu_samples`) when a session doesn't come from SQLite.

## Repository structure

| Path | Contents |
|---|---|
| `Firmware/` | Production ESP32-S3 firmware (PlatformIO). `src/main.cpp` handles BLE setup and the main loop, `include/sensor_collect.h` handles EMG/IMU acquisition and processing, and `include/data_packet.h` defines the 36-byte packet. |
| `apps/mobile_app/` | Expo / React Native app: `app/` (screens, components, hooks, SQLite layer), `lib/supabase.ts`, and `docs/` (architecture, screens, hooks, components). `final_all_sensor_data/` holds CSV exports of EMG and IMU samples formatted for Supabase import. |
| `prototype/` | Bring-up sketches and scripts written before the combined firmware: standalone EMG and IMU BLE sketches, `COMBINED_BLE` (the Arduino IDE predecessor of `Firmware/`), an I2C scanner, ICM-20948 examples, and Python serial loggers and plotters for IMU data. |
| `emg-master_matlab/` | A third-party MIT-licensed MATLAB EMG processing library (band-pass, 60 Hz notch, moving RMS, plotting), plus the team's live-plotting experiments: `main.m` (MATLAB Arduino support), `main.py` (Python serial port of it) and `sketch_emg/` (ESP32 ADC streamer). |
| `data/imu_data/` | IMU CSV captures from Nov 2025 bring-up: raw 9-DoF readings (`nine_dof_outputs/`) and yaw-only traces (`yaw_data_output/`). |
| `docs/software_arch_diagram/` | Mermaid source for the original software architecture diagram. |

## Tech stack

- **Firmware:** C++, Arduino framework, PlatformIO (`espressif32`), ESP32 BLE Arduino, SparkFun ICM-20948 library
- **Mobile:** TypeScript, React Native 0.81, Expo SDK 54, Expo Router, React Native Paper, react-native-ble-plx, expo-sqlite, react-native-chart-kit
- **Backend:** Supabase (`@supabase/supabase-js`)
- **Prototyping and analysis:** Python (pyserial, NumPy, pandas, matplotlib), MATLAB

## Getting started

### Firmware

You need [PlatformIO](https://platformio.org/) (CLI or the VS Code extension; the repo includes `Firmware.code-workspace`).

```bash
cd Firmware
pio run                    # builds env:esp32dev (board = esp32-s3-devkitc-1)
pio run -t upload          # flash the board
pio device monitor         # 115200 baud, USB CDC enabled via build_flags
```

`lib_deps` pulls in the SparkFun ICM-20948 library automatically, and BLE comes with the espressif32 platform. If you are using a different board, edit the pin `#define`s in `include/sensor_collect.h`. Note that the pin list in the header comment of `src/main.cpp` is out of date. Trust `sensor_collect.h`.

### Mobile app

The app uses `react-native-ble-plx`, which is a native module. **It won't run in Expo Go**, so you need a development build (`expo-dev-client` is installed). BLE also requires a physical phone.

```bash
cd apps/mobile_app
npm install
```

Create `apps/mobile_app/.env`. `lib/supabase.ts` reads these variables when the app loads:

```
EXPO_PUBLIC_SUPABASE_URL=...
EXPO_PUBLIC_SUPABASE_ANON_KEY=...
```

Then build and run a dev client. Either build locally:

```bash
npm run ios        # expo run:ios
npm run android    # expo run:android
```

or use EAS with the profiles in `eas.json` (`development`, `preview`, `production`, `ios-simulator`):

```bash
eas build --profile development --platform ios
npm start          # expo start; open in the dev client
```

**Using it:** turn on the shirt. In the app, go to **Home → Bench Press → Calibrate MVC**, choose a channel, and connect to `ESP32_WORKOUT`. Then start a session and record sets. Results appear under **History**. Turn on dev mode to show a **Database** tab for inspecting the SQLite tables.

> **Note:** older installs that still have the previous `samples` schema are migrated automatically by `initBleDb()`.

### Prototype scripts (optional)

The Python tools in `prototype/IMU/` and `emg-master_matlab/main.py` read from a serial port at 115200 baud. The port names are hard-coded (`COM3`, `/dev/cu.usbserial-0001`), so edit them before you run the scripts. The repo has no `requirements.txt`. The scripts import `pyserial`, `numpy`, `pandas` and `matplotlib`.

## Team

University of Waterloo Mechatronics Engineering, Capstone Design 2026 (project #14):

- **Nathan Xie** (software lead)
- Douglas Huang
- Colin Kwan
- Jeffrey Li
- J.D. Zhu

**Acknowledgements:** the EMG processing functions in `emg-master_matlab/` come from an open-source MIT-licensed MATLAB EMG library (see its `README.md` and `LICENSE`). The IMU examples in `prototype/IMU/` are based on SparkFun's ICM-20948 library examples.

## Links

- Project write-up (Notion): [EVA: A Wearable Gym Form-Correction System](https://successful-radiator-9f3.notion.site/EVA-A-Wearable-Gym-Form-Correction-System-183c6cb96df983a9981b8121bda48eda)
- [UW 2026 Mechatronics Capstone Designs](https://uwaterloo.ca/capstone-design/project-abstracts/2026-capstone-design-projects/2026-mechatronics-engineering-capstone-designs)
