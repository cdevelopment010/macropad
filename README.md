# Macropad

<!-- ![Completed Macropad](images/macropad_finished.jpg) -->

This is my first attempt at designing and building a custom PCB — a 10-key macropad with a rotary encoder, running on QMK firmware. I designed the PCB in KiCad, had it manufactured, and 3D printed a simple case to hold it together. This is **Version 1** — it works, but there are plenty of things I’d like to improve.

## ✨ Features
- 10 mechanical key switches
- Rotary encoder
- Raspberry Pi Pico MCU
- QMK firmware with custom macros
- 3D-printed case
- Hot-swappable switches (diodes soldered)

## 🛠 Parts List
- 10 × MX-style switches
- 10 × Kailh hot-swap sockets
- 11 × 1N4148 diodes
- 1 × EC11 rotary encoder
- 1 × Raspberry Pi Pico
- Keycaps (any compatible)
- M2 screws + heat-set inserts (case assembly)
- 3D-printed top & bottom plates

## 📂 Repository Structure
- /gerber/ – Gerber files for PCB manufacturing
- /kicad_project/ – Full KiCad project files
- /3d_case/ – STL and STEP files for the case
- /qmk_firmware/ – Custom QMK keymap and config files

## 🔧 Building
1. **Order the PCB** – Send the Gerber `.zip` to your chosen PCB manufacturer.
2. **Solder components** – Diodes, hot-swap sockets, encoder, Pico.
3. **Flash firmware** – Use QMK CLI or QMK Configurator with the included keymap.
4. **Assemble case** – 3D print parts, screw together.

## ⚠ Known Issues / V1 Limitations
- No layer indicator (planned for V2 with small OLED screen)
- Board size is chunky due to Pico footprint
- Only switches are hot-swappable
- Soldering could be cleaner (learning process!)

## 📹 Video
I documented the build in a short 5-minute video – watch here:  
[YouTube Link](https://your-youtube-link)

## 📜 License
This project is open-source under the MIT License – see [LICENSE](LICENSE) for details.