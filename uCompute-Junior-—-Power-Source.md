## ⚡ Dual-Source Power Infrastructure & NeoPixel Requirements

Understanding how power flows between the **Main USB-C port**, the **Raspberry Pi Pico USB port**, and the external expansion headers is vital for safe operation, especially in classroom environments where multiple cables are connected simultaneously.

---

### 🟢 1. The NeoPixel Power Constraint (USB-C Mandate)
The **NEOPIXEL** addressable LED header requires a stable **5V rail** to drive the WS2812B data protocol and lighting chips correctly. Because addressable LED strips can draw a high amount of current when multiple LEDs are lit up, this line has strict power infrastructure routing.

* **The Rule:** This 5V line on the NeoPixel connector is tied directly to the onboard **Type-C USB port connector** and is protected directly by the onboard **800mA resettable fuse (FUSE)**. 
* **The Pitfall:** If you only power the system by plugging a USB cable into the Raspberry Pi Pico's micro-USB/Type-C port, the NeoPixel connector **will not receive power**. To light up your addressable LED strips, you must feed power through the main board's USB-C port to benefit from both the high current path and the integrated safety fuse protection.


<img width="183" height="254" alt="image" src="https://github.com/user-attachments/assets/34b36a0a-3eb5-4863-95ff-5b1f09dd7c4b" />

---

### 🛡️ 2. Dual-USB Safe Coexistence (Backfeeding Protection)
A major engineering challenge with educational platforms is preventing accidental reverse-current loops when a student hooks up the main board power while the Raspberry Pi Pico is still plugged into a laptop for debugging or flashing code. 

Thanks to an interlocking dual-diode protection framework, **both USB lines can safely remain connected at the same time** without any risk of frying your computer's motherboard or the microcontroller:


```text
[Main USB-C Power (5V)]  ------> [ Schottky Diode D1 ] ----+
                                                           |---> [ Onboard 3.3V Regulator ]
[Pi Pico USB Power (5V)] ------> [ Pico Diode (Schottky) ]-+
```

1. **Onboard Protection (D1):** Your PCB integrates a high-efficiency Schottky isolation diode (**D1 - MBR120LSFT**). This diode acts as a one-way electrical valve, allowing external power to enter but strictly blocking any current from backing up into the computer's USB port if alternative power is introduced.
2. **Raspberry Pi Pico Native Protection:** The official Raspberry Pi Pico board houses its own internal silicon protection circuit (traditionally a Schottky diode or a smart P-channel MOSFET routing logic on the `VSYS` / `VBUS` lines). 

<img width="545" height="599" alt="image" src="https://github.com/user-attachments/assets/0ebc4461-d852-44b0-ab8d-70738acf9195" />


### 🔄 Dynamic Power Sourcing Behavior
Because both protection systems live in harmony, the hardware automatically handles power routing on the fly:
* Whichever USB port supplies the slightly higher voltage will seamlessly take over and feed the onboard `AP2114` 3.3V linear regulator.