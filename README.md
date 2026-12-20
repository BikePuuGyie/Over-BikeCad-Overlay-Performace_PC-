# Over-BikeCad-Overlay-Performace_PC
This is a performance overlay I created for PC (Windows) users. It is version 1.0.0, the initial release. Named "Over BikeCad," it is designed to be convenient and easy to use.
# 📊 Over-BikeCad-Overlay-Performace_PC — Real-Time Gaming Performance Overlay

**Over-BikeCad-Overlay-Performace_PC** is a lightweight, sleek, and customizable real-time performance monitoring overlay built with Python for Windows PCs and handheld gaming devices (such as ROG Ally, Legion Go, etc.). It automatically detects active games and displays essential FPS, frame time, hardware utilization, and graphics pipeline metrics right on top of your screen without interrupting your gameplay.

---

## 📸 Screenshots

> *Tip: Upload your PC screenshots to your repository inside an `assets/` folder and name them `overlay_preview.png` and `tray_menu.png`.*

| Performance Overlay UI | System Tray Controls |
| :---: | :---: |
| ![Overlay Screenshot](assets/overlay_preview.png) | ![System Tray Screenshot](assets/tray_menu.png) |

---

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
  * Semi-transparent, modern dark-glass aesthetic.
  * System tray integration for quick access to visibility, sizing, positioning, and drag-lock toggles.

---

## ⌨️ Hotkeys & Controls

Control the overlay seamlessly while in-game using global keyboard shortcuts or via the **System Tray icon** (right-click the icon in your Windows taskbar):

| Action | Shortcut | System Tray Option |
| :--- | :--- | :--- |
| **Show / Hide Overlay** | `Ctrl + Shift + F10` | `Show / hide` |
| **Cycle Overlay Size** | `Ctrl + Shift + F11` (or `F11`) | `Size` |
| **Change Screen Position** | `Ctrl + Shift + F12` | `Position` |
| **Move / Drag Overlay** | `F12` | `Unlock to drag` |
| **Close Application** | — | `Exit` |

---

## 🚀 Installation & How to Use

No Python installation is required! You can run the standalone Windows executable directly:

1. **Download:** Go to the [**Releases**](https://github.com/BikePuuGyie/Over-BikeCad-Overlay-Performace_PC/releases) page and download the latest `.exe` file.
2. **Bypass Windows SmartScreen (First Launch):**
   * Because this is an independent open-source tool without a paid Microsoft certificate, Windows Defender SmartScreen may show a *"Windows protected your PC"* pop-up.
   * Click **`More info`**, then click **`Run anyway`** to proceed.
3. **Run as Administrator (Required):**
   * Right-click the `.exe` file and select **`Run as administrator`**.
   * *Note: Administrator privileges are required so the overlay can stay on top of full-screen games and read low-level hardware/GPU metrics accurately.*
4. **Play:** Launch any game—the overlay will automatically detect it and start tracking performance!

---

## 🛠️ Running from Source (For Developers)

If you want to inspect, modify, or build the Python source code yourself:

1. Clone this repository:
   ```bash
   git clone https://github.com/BikePuuGyie/Over-BikeCad-Overlay-Performace_PC.git

   cd Over-BikeCad
   ```
2. Install the required dependencies and run the main script as an Administrator:
   ```bash
   python main.py
   ```

---

## 🤝 Contributing & Feedback

Contributions, bug reports, and feature requests are welcome! Feel free to open an **Issue** or submit a **Pull Request** if you have ideas to make **Over BikeCad** even better.

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
