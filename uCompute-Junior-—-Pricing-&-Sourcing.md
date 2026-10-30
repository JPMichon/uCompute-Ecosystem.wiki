# 🎓 uCompute Junior — Educational & Assembly Guide

The **uCompute Junior** is an accessible variant of the main uCompute development platform. Adopting a **"Bring Your Own Pico" framework**, it completely eliminates the need to solder complex surface-mount integrated circuits (like the raw QFN RP2040 chip). 

The entire project is driven by Open Hardware values and shared under the **CC BY-NC-SA 4.0** license. Since all manufacturing files (Gerbers, schematics) are freely accessible, schools and Fablabs can order, modify, or locally produce their own boards at a minimal cost, fostering total technological autonomy and frictionless knowledge sharing without budget constraints. It serves as the perfect hardware gateway for schools, high schools, Fablabs, and hobbyists taking their first steps into embedded electronics.


💵 **Budget-Friendly:** With an estimated cost around **$20 CAD** per board (including PCB, Pi Pico, and screen), it is the perfect low-cost solution to equip an entire classroom or Fablab.

*   **Option A: The Premium Color Framework (uComputeOS Native)**<br>
    $7.60 (Components + ST7789) + $2.00 (PCB) + $5.25 (Pico) = ~$14.85 CAD total per kit. <br>
*   **Option B: The Ultra-Budget Monochrome Terminal**<br>
    $5.65 (Components + SSD1306) + $2.00 (PCB) + $5.25 (Pico) = ~$12.90 CAD total per kit. <br>

> [!NOTE]
> If you are a beginner and have never ordered printed circuit boards before, you should know that there are many online platforms available. Personally, I use JLCPCB's services. If you want to test their website, you can use my referral link: **[JLCPCB](https://jlcpcb.com/?from=REDLD)**. This will allow you to get discount coupons for your first prints, while offering me credits to support and finance my future projects. Of course, you are under no obligation to do so, but it is an excellent way to give the channel a helping hand!

> 💡 **Batch Ordering Tip:** When ordering from JLCPCB, keep in mind that the minimum manufacturing quantity is **5 boards**, and there is very little to no price difference if you bump the quantity up to **10 boards**. The fixed setup costs mean that ordering 10 units costs almost the same as ordering 5. This makes group purchasing incredibly attractive for classrooms, clubs, or Fablabs, as you can split the international shipping fees and drive the cost-per-student down to its absolute minimum.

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
*   **Budget-Friendly STEM:** With an estimated cost of around **\$20 CAD (~15€)** per complete kit (including the raw PCB, a vanilla Pi Pico, and the screen), schools can equip an entire classroom on a highly contained budget.

---
---

## 📉 Project Cost Analysis & Sourcing Strategy

Managing production costs is a crucial factor when deploying hardware kits in educational environments or community workshops. The uCompute Junior architecture was intentionally optimized to leverage aggressive volume discount tiers. 

The table below provides a unified, realistic estimation of the components required to fully assemble the board (excluding the raw PCB matrix, the external display panel, and the vanilla Raspberry Pi Pico board). It compares the **unit pricing for a single prototype** against the **unit cost when sourcing components for a batch of 50 kits**.

### 💸 Unified Component Cost Breakdown (Prices in CAD)

| Component Category | Qty | Repères (Designators) | Unit Cost (1 Kit) | Unit Cost (50 Kit Batch) | Primary Supply Chain Channel |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Resistors** | 13 | R1, R2, R5, R6, R7, R8, R9, R10, R11, R12, R13 (0805 1% or 5%) | $1.30 | **$0.10** | AliExpress / Any Bulk Retailer |
| **Decoupling Capacitors** | 3 | C1, C2, C3 (10nF 0805) | $0.45 | **$0.06** | AliExpress / Any Bulk Retailer |
| **Capacitors**| 2 | C4, C15 (100uF SMT, Tantalum/Elec) | $1.20 | **$0.40** | AliExpress / Any Bulk Retailer |
| **Fuse** | 2 | D1 (MBR120LSFT Schottky) & FUSE (800mA 1206) | $1.20 | **$0.40** | AliExpress / Any Bulk Retailer |
| **Leds** | 4 | 3V3, 5V, RX, TX (SMD LED 0805) 2xRED 2XGREEN | $0.80 | **$0.20** | AliExpress / Any Bulk Retailer |
| **I2C Non-Volatile Storage**| 1 | U5 (CAT24CxxxWI-G, SOIC-8 EEPROM) | $0.60 | **$0.42** | AliExpress / Any Bulk Retailer |
| **Power Input Interface** | 1 | USB-C (HX TYPE-C 6P QTWT, SMT Power-Only) | $0.65 | **$0.35** | AliExpress / Any Bulk Retailer |
| **Extended Storage Slot** | 1 | U6 (SD_CARD_TF, Micro-SD Push-Pull SMT) | $1.20 | **$0.50** | AliExpress / Any Bulk Retailer|
| **Inter-Chip Local Buses** | 2 | I2C-1, I2C-2 (Right-Angle Conn-XH2.54-4PIN) | $0.30 | **$0.12** | AliExpress / Any Bulk Retailer |
| **Pin Headers**| 4 | U1 (2x20P Pi Pico), UART (2x6P Female 2.54) | $1.40 | **$0.60** | AliExpress / Any Bulk Retailer |
| **User Inputs & Acoustics**| 4 | BUZ, BTN1, BTN2, BTN3, RESET | $1.10 | **$0.45** | AliExpress / Any Bulk Retailer |
| **📦 TOTAL BOARD MATERIAL** | **37** | *Fully populated PCB (excluding Pico / Screen / Raw Board)* | **~$10.20 CAD** | **~$3.60 CAD** | *~65% direct cost reduction in volume* |

### 💡 Sourcing and Assembly Tips
* **Regrouping PCB orders:** When manufacturing your raw PCBs via JLCPCB or PCBWay, combine your shopping cart items to minimize international shipping overhead.
* **Component Selection:** Sourcing from platforms like AliExpress (via *Choice* bundle delivery options) keeps the raw kit cost highly affordable for school workshops, bringing the target cost-per-student down to roughly **$20 CAD**.
* **✂️ Smart Pin Header Sourcing (The Maker's Hack):** Instead of ordering specific sizes for every single male pin header configuration on the board (**H1**, **UART**, and **NEOPIXEL**), it is highly recommended and cheaper to buy standard **20-pin** or **40-pin breakable male pin header strips**. You can easily snap or cut them with flush cutters to the exact length required for each slot. This drastically simplifies your inventory management in classrooms and Fablabs.

## 📺 Core Components & Displays Cost Breakdown

To fully complete your budget projection, the table below outlines the costs for the core processing unit and the two interchangeable display options. This allows you to tailor the final kit price depending on whether a classroom focuses on low-cost monochrome terminal text or rich color GUI development.

### 💸 Core Units & Display Panels (Prices in CAD)

| Component / Part | Qty | Description & Use Case | Unit Cost (1 Unit / Retail) | Unit Cost (50+ Volume Bulk) | Primary Sourcing Channel |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Raspberry Pi Pico (Vanilla)** | 1 | Pre-assembled dual-core RP2040 board (no Wi-Fi), headers unpopulated. | $6.50 - $8.00 | **$5.00 - $5.50** | Official Pi Distributors (BuyPi / DigiKey) |
| **ST7789 SPI Color TFT** | 1 | 1.3" IPS Panel (240x240 pixels). Native option for full uComputeOS graphical experience. | $7.50 - $10.00 | **$3.50 - $4.50** | AliExpress (Choice Bundle) / Any Bulk Retailer |
| **SSD1306 I2C OLED** | 1 | 0.96" Monochrome Panel (128x64 pixels). Low-cost, low-power option for entry-level code. | $4.50 - $6.00 | **$1.80 - $2.30** | AliExpress / Any Bulk Retailer |

---

### 🧮 Final Estimated Kit Formulas (Target: ~$25 CAD)

Merging these figures and including a raw manufactured PCB matrix (~$2.00 CAD), the total cost of Ownership is.

*   **Option A: The Premium Color Framework (uComputeOS Native)**
    `$3.60 (Components) + $2.00 (PCB) + $5.25 (Pico) + $4.00 (ST7789 Color TFT) = ~$14.85 CAD total per kit.`
*   **Option B: The Ultra-Budget Monochrome Terminal**
    `$3.60 (Components) + $2.00 (PCB) + $5.25 (Pico) + $2.05 (SSD1306 OLED) = ~$12.90 CAD total per kit.`

> 💡 **The Maker's Reality Check:** Even when adding a high-quality 16GB MicroSD card (~$6.00 CAD) and structural hardware/standoffs to the premium formula, the complete kit easily sits comfortably **below the original $25.00 CAD target ceiling**. This leaves ample headroom for spare parts and classroom logistics.

---

## 📋 Detailed Bill of Materials (BOM)

For reference during assembly, here is the complete checklist of the 37 onboard components with their specific manufacturers' designators and footprints:

| Designator | Quantity | Component Name / Description | Package / Size |
| :--- | :---: | :--- | :--- |
| **3V3, 5V** | 2 | SMD LED 0805 | LED0805 |
| **BTN1, BTN2, BTN3** | 3 | TC-1102-A-J-R (Push-buttons) | SW-TH_4P-L6.0-W6.0-P4.50-LS6.5 |
| **BUZ** | 1 | BUZZER_12X9.5RM6.5 | BUZ-TH_BD12.0-P6.50-D0.6_SEA-1285F |
| **C1, C2, C3** | 3 | 10nf Capacitor | C0805 |
| **C4, C15** | 2 | 100uF Capacitor | CAP-SMD_BD5.0-L5.3-W5.3-LS6.3-FD |
| **D1** | 1 | MBR120LSFT (Schottky Protection Diode) | DO-214AC_L4.3-W2.7-LS5.3-RD |
| **FUSE1** | 1 | Resettable Fuse 800mA | F1206 |
| **H1** | 1 | Pin Header-2.54 (IO Extension Header) | HDR-TH_14P-P2.54-V-M |
| **I2C-1, I2C-2** | 2 | I2C expansion connectors | CONN-XH2.54-4PIN |
| **NEOPIXEL** | 1 | Pin Header-2.54 (Addressable LED output) | HDR-TH_3P-P2.54-V-M-1 |
| **P1** | 1 | SSD1306 OLED Header footprint | HDR-4X1/2.54 |
| **R1, R5, R6, R13** | 4 | 2k Resistor | R0805 |
| **R2** | 1 | 270r Resistor | R0805 |
| **R3, R4, R10** | 3 | 10k Resistor | R0805 |
| **R7, R8, R9** | 3 | 1k Resistor | R0805 |
| **R11, R12** | 2 | 5.1k Resistor | R0805 |
| **RESET** | 1 | SMD switch 3x6x2.5mm | SW-SMD_L6.0-W3.6-LS8.0 |
| **RX** | 1 | SMD LED 0805 (UART Activity) | LED0805-RD_BLUE |
| **TX** | 1 | SMD LED 0805 (UART Activity) | LED0805-RD_BLUE |
| **U1** | 2 | Female Header-2.54 (Main Socket for Pi Pico) | HDR-F_2.54_1X20P |
| **U5** | 1 | CAT24CxxxWI-G (I2C Configuration EEPROM) | SOIC-8 |
| **U6** | 1 | SD_CARD_TF (MicroSD Slot) | MICRO-USB-SMD_MICRO-SD |
| **U7** | 2 | Comm_MODULE Socket expansion | - |
| **UART** | 2 | Female Header-2.54 (Debugging Serial Port) | HDR-TH_HDR-M_2.54_1X6P |
| **USB-C** | 1 | HX TYPE-C 6P QTWT (Power Input) | TYPE-C-SMD_USB-TYPE-C-007 |

---