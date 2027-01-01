# Smart Home 4-Channel Relay Controller

A complete end-to-end **Embedded Systems & IoT** project for controlling a **4-channel relay module** using an **NXP LPC2129 / LPC2138** microcontroller, an **HC-05 Bluetooth module**, a **Rust (Axum) REST API**, a **Web Dashboard**, and a native **Android (Kotlin + Jetpack Compose)** application.

## Table of Contents

 1. [System Architecture](#1-system-architecture)
 2. [Key Features](#2-key-features)
 3. [Command Protocol & Serial Output](#3-command-protocol--serial-output)
 4. [Hardware Setup & Pinout](#4-hardware-setup--pinout)
 5. [Repository Structure](#5-repository-structure)
 6. [Microcontroller Firmware (Keil uVision4)](#6-microcontroller-firmware-keil-uvision4)
 7. [Rust Axum REST API (Wi-Fi / Serial Bridge)](#7-rust-axum-rest-api-wi-fi--serial-bridge)
 8. [Android Application (Kotlin + Jetpack Compose)](#8-android-application-kotlin--jetpack-compose)
 9. [Web Dashboard (Optional)](#9-web-dashboard-optional)
10. [Screenshots & Demo](#10-screenshots--demo)
11. [Troubleshooting](#11-troubleshooting)
12. [License](#12-license)

## 1. System Architecture

The system supports **two control pathways** so you can operate appliances either directly over Bluetooth from your phone or over your local Wi-Fi network via the Rust backend:

```text
                       ┌──► Mode A (Direct Bluetooth SPP / 9600 baud) ────────────────────┐
[Android App / Web UI] ┤                                                                  ▼
                       └──► Mode B (HTTP POST /control/{cmd}) ──► [Rust Axum API] ──► [HC-05]
                                                                                          │
                                                                                          ▼ (UART)
                                                                                 [LPC2129 / LPC2138]
                                                                                          │
                                                                                          ▼ (GPIO)
                                                                                [4-Channel Relay Bank]
                                                                           (Light, Light 1, Fan 1, TV)
```

## 2. Key Features

* **Dual Operating Modes:** Switch seamlessly between **Direct Bluetooth (HC-05)** and **Rust API (HTTP)** inside the Android app.
* **4-Channel Appliance Control:** Independent toggle switches with real-time status indicators for **Light**, **Light 1**, **Fan 1**, and **TV**.
* **Master Controls:** One-tap **All ON** and **All OFF** buttons to control all 4 channels at once.
* **Built-in Terminal Console:** Live timestamped `TX` / `RX` log and a manual command input bar for quick serial debugging.
* **Rust Serial Bridge:** Fast, memory-safe Axum HTTP server that forwards REST requests to the paired HC-05 virtual serial port.
* **Simulation & Hardware Ready:** Verified on both a physical **RB-53 (LPC2129)** development board and a **Proteus (LPC2138)** simulation schematic.

## 3. Command Protocol & Serial Output

All communication between the Android app, Rust API, HC-05, and LPC2129/LPC2138 uses single ASCII characters over **UART at 9600 baud (8N1)**.

| Relay Channel | Appliance | Bluetooth Char | Rust API Endpoint | Expected MCU Reply |
| :--- | :--- | :---: | :--- | :--- |
| **Relay 1** | Light | `A` | `POST /control/A` | `A-light turn ON` / `A-light turn OFF` |
| **Relay 2** | Light 1 | `B` | `POST /control/B` | `B-light 1 turn ON` / `B-light 1 turn OFF` |
| **Relay 3** | Fan 1 | `C` | `POST /control/C` | `C-fan1 turn ON` / `C-fan1 turn OFF` |
| **Relay 4** | TV | `4` or `D` | `POST /control/4` | `4-tv turn ON` / `4-tv turn OFF` |

### Sample Bluetooth Terminal Log

```text
16:24:59.390 Connected
16:25:01.050 A
16:25:02.120 A-light turn ON
16:25:05.110 B
16:25:06.180 B-light 1 turn ON
16:25:15.220 C
16:25:16.310 C-fan1 turn ON
16:25:22.410 4
16:25:23.500 4-tv turn ON
```

## 4. Hardware Setup & Pinout

### Bill of Materials (BOM)

* **Microcontroller:** NXP LPC2129 (RB-53 Development Board) / LPC2138 (Proteus Simulation)
* **Bluetooth Module:** HC-05 (Default 9600 baud, PIN: `1234` or `0000`)
* **Relay Module:** 4-Channel 5V Relay Module (Optocoupler isolated)
* **Power Supply:** 5V DC / USB power + jumper wires

### Option A: Physical Hardware Board (UART0 — Active-LOW Relays)

| Peripheral Pin | LPC2129 Pin | Function |
| :--- | :--- | :--- |
| HC-05 `RXD` | `P0.0` | `TXD0` |
| HC-05 `TXD` | `P0.1` | `RXD0` |
| Relay `IN1` (Light) | `P0.17` | GPIO Output (Active-LOW) |
| Relay `IN2` (Light 1) | `P0.18` | GPIO Output (Active-LOW) |
| Relay `IN3` (Fan 1) | `P0.19` | GPIO Output (Active-LOW) |
| Relay `IN4` (TV) | `P0.20` | GPIO Output (Active-LOW) |

### Option B: Proteus Simulation Schematic (UART1 — Active-HIGH LEDs)

| Peripheral Pin | LPC2138 Pin | Function |
| :--- | :--- | :--- |
| HC-05 `RXD` | `P0.8` | `TXD1` |
| HC-05 `TXD` | `P0.9` | `RXD1` |
| `RELAY 1` (LED-GREEN) | `P0.11` | GPIO Output (Active-HIGH) |
| `RELAY 2` (LED-GREEN) | `P0.12` | GPIO Output (Active-HIGH) |
| `RELAY 3` (LED-GREEN) | `P0.13` | GPIO Output (Active-HIGH) |
| `RELAY 4` (LED-GREEN) | `P0.14` | GPIO Output (Active-HIGH) |

## 5. Repository Structure

```text
SmartHomeRelay/
├── app/                         # Android Studio (Kotlin + Jetpack Compose) source code
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/smarthome/relay/
│           ├── MainActivity.kt
│           ├── ui/              # DashboardScreen.kt, TerminalSheet.kt
│           ├── data/            # BluetoothManager.kt, RustApiClient.kt
│           └── viewmodel/       # RelayViewModel.kt
├── rust-api/                    # Rust Axum + serialport HTTP-to-Bluetooth bridge
│   ├── Cargo.toml
│   └── src/main.rs
├── firmware/                    # Keil uVision4 C source code (main.c)
├── proteus/                     # Proteus simulation schematic (.pdsprj)
├── web-dashboard/               # Standalone dark-mode HTML/Tailwind web UI (index.html)
├── images/                      # Project photos and screenshots
│   ├── hardware_setup.jpg
│   ├── proteus_schematic.png
│   ├── android_app.png
│   └── terminal_output.png
└── README.md
```

## 6. Microcontroller Firmware (Keil uVision4)

1. Open **Keil uVision4** and create a new project targeting **NXP LPC2129** (or **LPC2138** for Proteus).
2. Add the default `Startup.s` and your `firmware/main.c`.
3. Configure UART for **9600 baud @ 15 MHz PCLK** (`U0DLL = 97`, `U0DLM = 0`, `U0LCR = 0x03`).
4. Go to **Options for Target → Output** and check **Create HEX File**.
5. Build the target (`F7`) and flash the `.hex` file to your RB-53 board using Flash Magic (or load it into the LPC2138 component in Proteus).

## 7. Rust Axum REST API (Wi-Fi / Serial Bridge)

The Rust backend listens on port `3000` and forwards incoming HTTP `POST` commands to the HC-05 serial port.

### Dependencies (`rust-api/Cargo.toml`)

* `axum = "0.8"`
* `tokio = { version = "1", features = ["full"] }`
* `serialport = "4"`
* `serde = { version = "1", features = ["derive"] }`

### Setup & Run

1. **Pair HC-05 with your PC:**
   * **Linux:** Bind the HC-05 MAC address to `/dev/rfcomm0`:
     ```bash
     sudo rfcomm bind /dev/rfcomm0 XX:XX:XX:XX:XX:XX 1
     ```
   * **Windows:** Pair HC-05 in Bluetooth settings and check the outgoing COM port (e.g., `COM5`) in Device Manager.
2. Update `port_name` in `rust-api/src/main.rs` to match your port.
3. Start the server:
   ```bash
   cd rust-api
   cargo run
   ```
4. **Test with `curl`:**
   ```bash
   curl -X POST http://localhost:3000/control/A   # Light
   curl -X POST http://localhost:3000/control/B   # Light 1
   curl -X POST http://localhost:3000/control/C   # Fan 1
   curl -X POST http://localhost:3000/control/4   # TV
   ```

### Sample JSON Response

```json
{
  "command": "A",
  "device": "Light",
  "mcu_reply": "A-light turn ON"
}
```

## 8. Android Application (Kotlin + Jetpack Compose)

### Permissions (`AndroidManifest.xml`)

* **Android 12+ (API 31+):** `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`
* **Android 11 & below:** `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`
* **Rust API Mode:** `INTERNET` and `android:usesCleartextTraffic="true"` inside `<application>` (required for local HTTP).
* **Bluetooth SPP UUID:** `00001101-0000-1000-8000-00805F9B34FB`

### Building & Installing the APK

1. Open the root folder in **Android Studio** and let Gradle sync.
2. Build the APK via **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Locate `app-debug.apk` in `app/build/outputs/apk/debug/` and install it on a physical Android phone.
4. *(Optional)* Upload the `.apk` under **GitHub Releases** so others can download and install it directly.

## 9. Web Dashboard (Optional)

A standalone single-file dark-mode web dashboard (`web-dashboard/index.html`) is also included:

* Includes a **Simulation Mode** toggle for offline UI testing without hardware.
* Switch off Simulation Mode and set your Rust API URL (default `http://localhost:3000`) for live control.
* *Note:* When using the browser with your local Rust server, enable CORS in Axum using `tower-http`'s `CorsLayer::permissive()`.

## 10. Screenshots & Demo

> Place your photos and screenshots inside the `images/` folder and make sure the filenames match below.

### Hardware Setup (LPC2129 + HC-05 + 4-Channel Relay)
![Hardware Setup](images/hardware_setup.jpg)

### Proteus Simulation Schematic
![Proteus Schematic](images/proteus_schematic.png)

### Android App & Bluetooth Terminal Output

| Smart Home Relay App | Bluetooth Terminal Output |
| :---: | :---: |
| ![Android App](images/android_app.png) | ![Terminal Output](images/terminal_output.png) |

## 11. Troubleshooting

* **Garbled characters (``) in Bluetooth Terminal:** Baud rate mismatch. Verify the HC-05 is configured for **9600 baud** and that your LPC2129 PCLK / `U0DLL` (or `U1DLL`) divisor matches 9600 baud.
* **`ERR Connect to the HC-05 first` in Android Emulator:** The Android Emulator does not support physical Bluetooth hardware. Install the APK on a real Android phone for Bluetooth Mode, or switch to **Rust API Mode** and use `http://10.0.2.2:3000` to reach your PC's `localhost:3000`.
* **Relays work in reverse (ON when they should be OFF):** Most 4-channel relay modules are **Active-LOW** (`IOCLR0` = ON, `IOSET0` = OFF), whereas Proteus LEDs connected to GND are **Active-HIGH** (`IOSET0` = ON, `IOCLR0` = OFF). Adjust your `toggle_relay()` function accordingly.
* **Android App cannot reach Rust API over Wi-Fi:** Ensure both your phone and PC are on the same Wi-Fi network, use your PC's local IP (e.g., `http://192.168.1.10:3000`), and allow port `3000` through your firewall.

## 12. License

This project is open-source and licensed under the [MIT License](LICENSE).
