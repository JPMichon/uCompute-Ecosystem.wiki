# uCompute Junior — Power Source & Hardware Protection (REV 1.1)

The power delivery and hardware protection of the **uCompute Junior (REV 1.1)** ensure safe operation across environments like classrooms and Fablabs.

---

## 🟢 1. The NeoPixel Power Constraint (USB-C Mandate)
* **The Rule:** The 5V line on the **NEOPIXEL** header connects directly to the main **Type-C USB port**, protected by the onboard **800mA resettable PPTC fuse (FUSE)**.
* **The Pitfall:** Powering the system exclusively via the Raspberry Pi Pico's native USB port means the NeoPixel connector **receives no power**. (Main board USB-C power or 5V from H1) are required for addressable LED strips.

> [!NOTE]
> **Best Practice:** It is highly recommended to use a standard **USB power bank** to power the main USB-C port rather than a computer port. Since this Type-C connector is strictly wired for power (no data lines connected), using a battery pack provides total electrical isolation and fully protects your computer's motherboard from accidental external shorts during experimentation.

---

## 🛡️ 2. Dual-USB Safe Coexistence (Backfeeding Protection)
1. **Onboard Schottky Diode (D1):** An isolation diode (**D1 - MBR120LSFT**) permits external power while blocking current from backfeeding into a debugging computer's USB port.
2. **Raspberry Pi Pico Protection:** Features internal silicon protection on VBUS/VSYS lines, prioritizing the higher voltage source.

---

## ⚡ 3. Power Rails & Resettable Fuse
* **PPTC Resettable Fuse (FUSE):** An **800mA fuse** (1206 package) protects the main USB-C input against overcurrent and shorts, resetting automatically.
* **3.3V Power Rail:** Powered by the Pico's linear regulator to supply peripherals like the EEPROM (`U5`), MicroSD slot (`U6`), and displays.

---

## 🔌 4. Alternative Power Sourcing via Header H1 (Prototyping)
* **Alternative 5V Input:** Applying regulated 5V to **Pin 1 of H1** powers the global 5V rail.
* **Safety & Protection:** 
  * Connects **downstream** of `FUSE` and `D1`, meaning **no native 800mA fuse protection** is active; external supplies must be current-limited.
  * Schottky diode **D1** prevents backfeeding into the USB-C port.
* **Peripheral Activation:** Powers the **NEOPIXEL** rail and feeds the Pico for 3.3V generation.

> [!WARNING]
> **DO NOT connect USB-C while powering via H1 5V pin.** Dual 5V sources cause voltage instability or hardware risks.
---

## 📟 5. Hardened I/O Port & GPIO Protection
* **UART Console Header Protection:** 
  * **100 Ω resistors** (`R14`, `R15`) limit current on `TX` (`GP00`) and `RX` (`GP01`).
  * Schottky diode **D2 (MBR120LSFT)** blocks spikes from reaching the 3.3V core.
  * Diagnostic **TX (Red)** and **RX (Green)** LEDs use **2 kΩ** resistors (`R5`, `R6`).
* **Buzzer GPIO Driver Protection:** A **1 kΩ resistor** (`R2`) on the transistor `Q1` base safeguards `GP16` during PWM switching.