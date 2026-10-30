# 🎓 uCompute Junior — Educational & Assembly Guide

The **uCompute Junior** is an accessible, stripped-down variant of the main uCompute development platform. Adopting a **"Bring Your Own Pico" framework**, it completely eliminates the need to solder complex surface-mount integrated circuits (like the raw QFN RP2040 chip). 

By welcoming a standard pre-assembled Raspberry Pi Pico board, it serves as the perfect hardware gateway for schools, high schools, Fablabs, and hobbyists taking their first steps into embedded electronics.

---

## 📺 Dual Display Versatility (Color TFT vs. Economy OLED)

One of the most notable features of the uCompute Junior PCB is its **dual-display footprint infrastructure**. Instead of locking the builder into a single display type, the board integrates overlapping hardware footprints, leaving you completely free to solder the interface best suited for your project or budget:

1. **High-Resolution Color Option (SPI Bus):** Install a **1.3" IPS ST7789 TFT screen (240x240 pixels)**. This option delivers vibrant color graphics, smooth rendering, and is the native display choice for exploring the rich visual interfaces of **uComputeOS**.
2. **Economic Monochrome Option (I2C Bus):** Solder a classic **0.96" SSD1306 OLED screen (128x64 pixels)**. This low-cost, highly accessible option drastically reduces power consumption and simplifies coding, making it perfect for basic diagnostics, text readouts, and entry-level programming classes.

This hardware flexibility allows schools to reuse the exact same PCB across different academic levels—starting with basic OLED text animations and graduating later to full-color GUI development.

---

## 🛠️ Built for Hand-Soldering & Classrooms

Unlike industrialized boards, every design choice on the uCompute Junior was made to reduce entry barriers and optimize low-cost local assembly:

*   **Comfortable 0805 Footprints:** The smallest discrete components (resistors and capacitors) use the **0805 metric format**. This size is ideal for learning hand-soldering, as components are clearly visible and easy to manipulate using standard tweezers.
*   **No Complex Hot-Air Tools Required:** The board eliminates micro-components with hidden or microscopic pins (like QFN or BGA packages). A traditional soldering iron with a fine tip and good quality solder wire is all you need to bring the board to life in under an hour.
*   **Budget-Friendly STEM:** With an estimated cost of around **\$25 CAD (~17€)** per complete kit (including the raw PCB, a vanilla Pi Pico, and the screen), schools can equip an entire classroom on a highly contained budget.

---
---

## 📉 Project Cost Analysis & Sourcing Strategy

Managing production costs is a crucial factor when deploying hardware kits in educational environments or community workshops. The uCompute Junior architecture was intentionally optimized to leverage aggressive volume discount tiers. 

The table below provides a unified, realistic estimation of the components required to fully assemble the board (excluding the raw PCB matrix, the external display panel, and the vanilla Raspberry Pi Pico board). It compares the **unit pricing for a single prototype** against the **unit cost when sourcing components for a batch of 50 kits**.

### 💸 Unified Component Cost Breakdown (Prices in CAD)

| Component Category | Qty | Repères (Designators) | Unit Cost (1 Kit) | Unit Cost (50 Kit Batch) | Primary Supply Chain Channel |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Basic Passive Components** | 13 | R1, R2, R5, R6, R7, R8, R9, R10, R11, R12, R13 (0805 1%) | $1.30 | **$0.10** | North American Distributors (DigiKey/Mouser) |
| **Decoupling Capacitors** | 3 | C1, C2, C3 (10nF 0805) | $0.45 | **$0.06** | North American Distributors (DigiKey/Mouser) |
| **Bulk Storage Capacitors**| 2 | C4, C15 (100uF SMT, Tantalum/Elec) | $1.20 | **$0.40** | Industrial Suppliers (LCSC / DigiKey) |
| **Circuit Protection** | 2 | D1 (MBR120LSFT Schottky) & FUSE1 (800mA 1206) | $1.20 | **$0.40** | Industrial Suppliers (LCSC / DigiKey) |
| **Visual Indicators** | 4 | 3V3, 5V, RX, TX (SMD LED 0805) | $0.80 | **$0.20** | Any Online Component Vendor |
| **I2C Non-Volatile Storage**| 1 | U5 (CAT24CxxxWI-G, SOIC-8 EEPROM) | $0.60 | **$0.42** | North American Distributors (DigiKey) |
| **Power Input Interface** | 1 | USB-C (HX TYPE-C 6P QTWT, SMT Power-Only) | $0.65 | **$0.35** | Industrial Suppliers (LCSC - `C18357552`) |
| **Extended Storage Slot** | 1 | U6 (SD_CARD_TF, Micro-SD Push-Pull SMT) | $1.20 | **$0.50** | Industrial Suppliers (LCSC / Attend) |
| **Inter-Chip Local Buses** | 2 | I2C-1, I2C-2 (Right-Angle Conn-XH2.54-4PIN) | $0.30 | **$0.12** | Any Online Component Vendor / LCSC |
| **Mechanical Socket Headers**| 4 | U1 (2x20P Pi Pico), UART (2x6P Female 2.54) | $1.40 | **$0.60** | Any Online Component Vendor (Sécables) |
| **User Inputs & Acoustics**| 4 | BUZ, BTN1, BTN2, BTN3, RESET | $1.10 | **$0.45** | Any Online Component Vendor / DigiKey |
| **📦 TOTAL BOARD MATERIAL** | **37** | *Fully populated PCB (excluding Pico / Screen / Raw Board)* | **~$10.20 CAD** | **~$3.60 CAD** | *~65% direct cost reduction in volume* |

---