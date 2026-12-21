# 🚀 OVER BIKECAD v1.0.2 — Real-Time PC & Handheld Performance Overlay

> **Lightweight, frosted rose-pink acrylic telemetry overlay** engineered for Windows PCs and Gaming Handhelds (**ROG Ally, Legion Go, Steam Deck on Windows**). Built on native ETW frame tracing and LibreHardwareMonitor with near-zero FPS overhead.

---

## ✨ What's New in v1.0.2

* 📊 **New F6 Hardware Graph Mode:** Live landscape sparkline graphs for **CPU, GPU/VRAM, RAM, PSU Total Power, and Storage (NVMe/SSD/HDD)** with color-coded health thresholds (**Green / Yellow / Red**).
* 🧠 **System Health & Maintenance Advisor:** Automatically detects thermal throttling risks, slow HDD asset streaming bottlenecks, single-thread CPU limits, and high memory pressure.
* 🌸 **Refined Clear Rose-Pink Glass UI:** Enhanced frosted acrylic blur tint with crisp contrast for bright and dark in-game scenes.
* 🎛️ **Full Tray & Hotkey Control:** Instant switching between **Full Overlay**, **F5 Compact Pill**, and **F6 Hardware Graph** modes.

---

## 🖼️ v1.0.2 Modes Showcase

### 📊 1. Hardware & Landscape Graph Mode (`F6`)
<img src="./assets/ss_ob1.JPG" alt="OVER BIKECAD v1.0.2 Hardware Graph Mode" width="720"/>

* Tracks **CPU (Cores/Threads, Temp, Wattage)**, **GPU & VRAM**, **RAM Speed & Usage**, **Total System Power (PSU)**, and **Storage Read/Write Speeds** in real time.
### 🎮 2. Full Telemetry & Graphics Pipeline Overlay
<img src="./assets/ss_ob2.JPG" alt="OVER BIKECAD v1.0.2 Full Overlay Detail" width="720"/>

* Displays **Live FPS, Frame-Time Graph, 1% / 0.1% Lows**, **CPU/GPU Temps & Wattage**, **Game vs. System VRAM split**, and active **Graphics Pipeline** (**DLSS / FSR / XeSS, Frame Gen, Ray Tracing, Reflex / Anti-Lag 2**).

---

### ⚡ 3. Minimal Compact Pill Mode (`F5`)
<img src="./assets/ss_ob3.JPG" alt="OVER BIKECAD v1.0.2 Compact Pill Mode" width="720"/>

* Ultra-clean floating **FPS + Frame Generation** indicator for distraction-free gameplay on handhelds and monitors.

---

## ⌨️ Hotkeys & Quick Controls

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| **`F5`** | **Compact Mode** | Toggle between Full Overlay and Mini FPS Pill |
| **`F6`** | **Graph Mode** | Switch to live CPU / GPU / RAM / PSU / Storage Graphs |
| **`F11`** | **Overlay Scale** | Cycle overlay size (`1x` Normal / `2x` Handheld Large) |
| **`F12`** | **Position / Drag** | Cycle screen corners or unlock to drag anywhere |
| **`Ctrl + Shift + F10`** | **Show / Hide** | Instantly toggle overlay visibility in-game |

# Over-BikeCad-Overlay-Performance_PC_Handhelds
This is a performance overlay I created for PC (Windows) & Handhelds gaming devices users. It is version 1.0.0, the initial release. Named "Over BikeCad," it is designed to be convenient and easy to use.
# 📊 Over-BikeCad-Overlay-Performance_PC_Handhelds_Real-Time Gaming Performance Overlay

**Over-BikeCad-Overlay-Performance** is a lightweight, sleek, and customizable real-time performance monitoring overlay built with C#/.NET 8 for Windows PCs and handheld gaming devices (such as ROG Ally, Legion Go, etc.). It automatically detects active games and displays essential FPS, frame time, hardware utilization, and graphics pipeline metrics right on top of your screen without interrupting your gameplay.

---

## 📸 Screenshots

### ✨ v1.0.1 (Clear Pink Glass UI & Compact Mode)

| Full Telemetry Overlay | Compact Pill Mode (`F5`) | System Tray Controls |
| :---: | :---: | :---: |
| ![Overlay v1.0.1](assets/overlay_v101.png.JPG)|![Compact Mode v1.0.1](https://github.com/BikePuuGyie/Over-BikeCad-Overlay-Performace_PC-/blob/main/assets/%20compact_v101.png.JPG)| ![System Tray v1.0.1](assets/tray_v101.png.JPG) |

## 🔍 Smart Bottleneck & Stutter Diagnostics

Stop guessing why your FPS drops or stutters. **OVER BIKECAD** analyzes real-time CPU thread saturation, GPU load, and frame-time spikes to tell you **exactly what is limiting your performance**—and how to fix it.

### ⚠️ Single-Thread CPU Bottleneck Detection
<img src="./assets/cpu-bottleneck.JPG" alt="CPU Bottleneck Detection" width="420"/>

* **Detects hidden CPU limits** even when overall CPU usage looks low (`23%` total, but **Max thread hits 92%**), advising you to lower crowd, traffic, or physics settings.

---

### ⚡ Shader & Asset Stutter Diagnostics
<img src="./assets/stutter.JPG" alt="Stutter Detection" width="420"/>

* **Catches micro-stutters** (`722.5 ms` spike) even at a locked `120 FPS`, pinpointing shader compilation or asset streaming issues.

---

### ✨ What It Tracks in Real Time:
* **True Bottleneck Analysis:** Separates GPU limits, multi-core usage, and single-thread bottlenecks (`Max thread`).
* **Frame-Time Consistency:** Live frame-time graph with `1% low`, `0.1% low`, and `Longest (1m)` spike tracking.
* **Memory & Pipeline Breakdown:** Splits **Game VRAM** vs. **System/Other VRAM**, plus active upscalers, frame generation, and power draw (`W`).

---

### 📦 v1.0.0 (Initial Release)

| Performance Overlay UI | System Tray Controls |
| :---: | :---: |
| ![Overlay v1.0.0](assets/overlay_preview.png.jpg) | ![System Tray v1.0.0](assets/tray_menu.png.jpg) |

## ✨ Why Gamers Love OVER BIKECAD

> **The Smartest Real-Time Gaming Overlay for Windows PC & Handhelds!** 🚀🔥💻

* **Zero FPS Drop:** 🚀 Built with ultra-lightweight native telemetry—zero impact on your gameplay.
* **Smart Bottleneck Detection:** 📊 Tells you immediately whether your GPU, a single CPU thread, or VRAM is holding you back.
* **True Frame Gen & Pipeline Detection:** 📈 Shows real base FPS vs. generated FPS (`2× FG`), plus active Upscaler (DLSS/FSR/XeSS), Ray Tracing, and Reflex/Anti-Lag status.
* **Full Hardware & Handheld Telemetry:** ⚙️ Live Frame-Time graph, `1%` & `0.1%` lows, CPU/GPU Temps (`°C`), Wattage (`W`), and Battery `%` for ROG Ally / Legion Go.
* **Clear Pink Glass UI + `F5` Compact Mode:** 💎 Sleek see-through acrylic design—press `F5` anytime to switch between full stats and a minimal FPS pill bar!

## ✨ Key Features

* **🎯 Smart Window Detection:** Automatically detects when a game is running and dynamically follows the active foreground window.
* **⚡ Advanced FPS & Frame Time Metrics:**
  * Real-time **FPS** counter with live frame-time graph.
  * **1% Low**, **0.1% Low**, and **Longest Frame Time (last minute)** tracking to spot micro-stutters.
* **🖥️ Detailed Hardware & Memory Monitoring:**
  * **GPU & CPU Usage** percentages with visual progress bars.
  * **Busiest Thread** load tracking.
  * **RAM Breakdown:** Separates **Game RAM** vs. total **System RAM**.
  * **VRAM Breakdown:** Shows **Game VRAM** vs. **Other Apps** against your **Windows VRAM Budget**.
* **🎮 Graphics Pipeline Detection:**
  * Automatically detects active **Upscaler** (FSR/DLSS/XeSS), **Frame Generation**, **Ray Tracing**, **Neural Rendering**, and **Low Latency** modes.
* **🖱️ Unobtrusive & Customizable UI:**
  * CPU/GPU Temp (°C), Wattage (W), and Battery %.
  * Semi-transparent, modern dark-glass aesthetic.
  * System tray integration for quick access to visibility, sizing, positioning, and drag-lock toggles.

---

## ⌨️ Hotkeys & Controls

Control the overlay seamlessly while in-game using global keyboard shortcuts or via the **System Tray icon** (right-click the icon in your Windows taskbar):

| Action | Shortcut | System Tray Option |
| :--- | :--- | :--- |
| **Show / Hide Overlay** | `Ctrl + Shift + F10` | `Show / hide` |
| **Cycle Overlay Size** | `Ctrl + Shift + F11` (or `F11`) | `1x / 2x` |
| **Change Screen Position** | `Ctrl + Shift + F12` | `Position` |
| **Move / Drag Overlay** | `F12` | `Unlock to drag` |
| **Close Application** | — | `Exit` |
| **Toggle Compact / Full Mode** | F5 | Compact Mode (FPS + FG) |
---

## 🚀 Installation & How to Use

You can run the Setup.exe Windows executable directly:

1. **Download:** Go to the [**Releases**](../../releases) page and download the latest `.exe` file.
2. **Bypass Windows SmartScreen (First Launch):**
   * Because this is an independent open-source tool without a paid Microsoft certificate, Windows Defender SmartScreen may show a *"Windows protected your PC"* pop-up.
   * Click **`More info`**, then click **`Run anyway`** to proceed.
3. **Run as Administrator (Required):**
   * Right-click the `.exe` file and select **`Run as administrator`**.
   * *Note: Administrator privileges are required so the overlay can stay on top of full-screen games and read low-level hardware/GPU metrics accurately.*
4. **Play:** Launch any game—the overlay will automatically detect it and start tracking performance!

---

## 🤝 Contributing & Feedback

Contributions, bug reports, and feature requests are welcome! Feel free to open an **Issue** or submit a **Pull Request** if you have ideas to make **Over BikeCad** even better.

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
