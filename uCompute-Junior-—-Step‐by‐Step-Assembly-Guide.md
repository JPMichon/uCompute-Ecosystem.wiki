# 🛠️ uCompute Junior — Step-by-Step Assembly Guide

This manual covers the step-by-step soldering sequence for the uCompute Junior (REV 1.0). Follow this precise chronological order (soldering from the lowest profile components to the tallest mechanical parts) to ensure a smooth and clean assembly process.


<img width="1115" height="734" alt="image" src="https://github.com/user-attachments/assets/680131aa-7a45-4302-ba1e-2f04e4b2e130" />

---

## ⚡ Step 1: Low-Profile Surface Mount Technology (SMT)

Start by soldering the smallest surface-mount discrete passive and active components. Use a fine soldering iron tip or a small hot plate setup.

1. **Resistors (0805):** Solder **R1 to R13**. Double-check value placements from the BOM checklist (especially the 1k/2k resistor ladder values around the buttons to prevent analog sampling drift).
2. **Capacitors (0805):** Solder **C1, C2, and C3** (10nF).
3. **Status Indicators & Signal LEDs (0805):** Solder the **3V3, 5V, RX, and TX** surface-mount LEDs. 
   * *⚠️ Crucial Polarization:* Align the green cathode marker bar on the bottom of the LED package with the thick lines silk-screened on the PCB board.
4. **Resettable Fuse (1206):** Solder **FUSE1** (800mA).
5. **Schottky Protection Diode:** Solder **D1** (MBR120LSFT). 
   * *⚠️ Orientation:* Match the thick white line on the diode housing package with the white orientation ring bar on the PCB layout footprint.

---

## 🔌 Step 2: Integrated Circuits & Medium-Profile SMT Parts

1. **USB-C Input Jack:** Solder the 6-pin **USB-C** power receptacle interface. First, securely tack down the structural metal shielding anchors to the frame pads, then precisely solder the 6 tiny power routing logic lines at the back.
2. **I2C Configuration EEPROM:** Solder **U5** (SOIC-8 chip package). Match the pin 1 small dot or beveled indentation on the plastic IC with the corresponding line marker on the PCB layout.
3. **Storage Slot Module:** Solder the **U6** MicroSD slot cage. Align and secure its structural base pins, then solder the independent signal pads cleanly without bridging.
4. **Tantalum Bulk Capacitors:** Solder **C4 and C15** (100uF cylindrical/rectangular footprints). Ensure correct positive pad alignment.
5. **Reset Micro Switch:** Solder the tactile **RESET** SMD button interface.

---

## 🔊 Step 3: Through-Hole Peripherals & User Controls

Flip the card or anchor it firmly on your workbench to manage the mechanical through-hole hardware units.

1. **Acoustic Sounder:** Solder the **BUZZER** unit. Note that the long wire leg represents the positive terminal flag.
2. **User Control Inputs:** Solder **BTN1, BTN2, and BTN3** (mechanical tactile push-buttons) underneath the display subframe. Snap them firmly into their through-hole sockets before flowing solder onto the backside pins.

---

## 📌 Step 4: Headers & Expansion Socket Strips

For perfect alignments, insert your pin arrays squarely and utilize a breadboard or component headers to keep things flat while soldering.

1. **Main Raspberry Pi Pico Socket:** Place the two **U1 (2x20P)** female header rows onto the board. Insert a vanilla Pi Pico board with pre-soldered male pins inside them to serve as a jig, flip the assembly over, and solder all 40 structural layout pins.
2. **Expansion Buses & I/O Arrays:** Cut a single high-density long breakable male header strip down to the precise lengths required using flush wire cutters:
   * **H1 Extension:** Cut an exact **1x14P** row array.
   * **UART Header:** Cut a **1x6P** row array.
   * **NEOPIXEL Header:** Cut a **1x3P** row array.
3. **Communication Expansion Blocks:** Solder the **U7** Add-On header socket set at the top-right corner.

---

## 📺 Step 5: Screen Interface Final Integration

Choose **ONLY ONE** display panel variant based on your specific workshop goals. Do not populate both display footprints at the same time.

*   **Option A — 1.3" IPS ST7789 Color TFT Screen:** Solder standard female 2.54mm header blocks matching the length of the display pins into the designated `IPS 1.3 240x240 ST7789` vertical pad rows. Secure the screen to the PCB matrix using nylon hardware standoffs to relieve mechanical solder pad stress.
*   **Option B — 0.96" SSD1306 Monochrome OLED Screen:** Solder a custom short **1x4P** socket strip or route the pins directly into the alternate `SSD1306 (Alt Display)` layout row.
