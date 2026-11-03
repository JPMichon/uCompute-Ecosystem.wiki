<table border="0">
  <tr>
    <td width="30%" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/fea77655-a010-4d76-ba40-8e0c6be2f617" width="220" alt="uCompute Ecosystem Logo">
    </td>
    <td width="70%" valign="top">
      <h2>🌐 Welcome to the uCompute Ecosystem</h2>
      <p>
        The <strong>uCompute Ecosystem</strong> is an autonomous, highly modular embedded development platform engineered to bridge the gap between classic retro-computing principles and modern microcontroller architectures. 
      </p>
      <p>
        Powered by standard <strong>MicroPython</strong>, this centralized documentation hub serves as an umbrella architecture guides, cross-platform communication stacks, and educational hardware nuances shared across all official board iterations and sub-projects.
      </p>
    </td>
  </tr>
</table>

## 🐙 Mapping the Ecosystem & Repositories

The **uCompute Wiki** serves as the overarching documentation umbrella for the entire hardware and software ecosystem. While architectural principles, communication stacks, and step-by-step guides are synchronized here, each specific hardware variant and sub-project maintains its own dedicated GitHub repository containing Gerber fabrication files, Bills of Materials (BOM), and native test codes:

*   💻 **[Core RP2040 uCompute Platform](https://github.com/JPMichon/RP2040_uCompute)**: The original flagship autonomous board featuring the RP2040 microcontroller, core peripheral layouts, and base extension slot designs.
*   🚀 **[Next-Gen RP2350 uCompute2](https://github.com/JPMichon/RP2350_uCompute2)**: The hardware evolution tracking the Raspberry Pi Pico 2 architecture, leveraging enhanced IO capabilities and the dual ARM Cortex-M33 pipeline.
*   🎓 **[uCompute Junior (uComputeJr)](https://github.com/JPMichon/uComputeJr)**: The educational, cost-effective "Bring Your Own Pico" edition tailored for schools and Fablabs, leveraging hand-solderable 0805 components.
*   🤖 **[uCompute Rover](https://github.com/JPMichon/uCompute_Rover)**: The modular 4WD mobile robotics platform integrating power routing, sensor matrices (GPS, Sonar, ToF), and autonomous navigation scripts.

> 💡 **Important Note for Makers & Educators:** 
> The **uCompute Ecosystem** is a user-friendly wrapper built on standard **MicroPython**, meaning all documentation, tips, and tricks can be apply directly to any **standard Raspberry Pi Pico board**.

---

## 📖 What You Will Find in This Wiki

This hub compiles comprehensive hardware and software guidelines, structured into specialized sections to match your current platform:

### 🎓 uCompute Junior (Bring your own PICO)
*   [uCompute Junior — Assembly Guide](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-Junior-%E2%80%94-Assembly-Guide) — Step-by-step hand-soldering instructions, 0805 component tracking, and safety verification tips.
*   [uCompute Junior — Power Source & Protections](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-Junior-%E2%80%94-Power-Source-&-Hardware-Protection) — Deep dive into the electrical isolation rails, USB power input handling, and voltage regulators.
*   [uCompute Junior — Pricing & Sourcing](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-Junior-%E2%80%94-Pricing-&-Sourcing) — Complete Bill of Materials (BOM), interactive ordering advice, and cost optimization for schools.
*   [uCompute Junior — Architecture & Compatibility Notes](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-Junior-%E2%80%94-Compatibility-Notes) — Understanding the 99% shared DNA framework, missing GPIO workarounds, and robust coding rules for educators.


### 💻 uCompute & uCompute2 or uCompute Junior (Core System Hardware & Subtleties)
* [The uCompute Board Family: Comparison & Hardware Nuances](https://github.com/JPMichon/uCompute-Ecosystem/wiki/The-uCompute-Board-Family:-Comparison-&-Hardware-Nuances) — The uCompute Ecosystem shares a common hardware DNA optimized for modularity
*   [uCompute — User Buttons Particularities](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-User-Buttons-Particularities) — Hardware circuit of the analog resistor ladder, hardware debouncing filters, and 16-bit ADC window tables.
*   [uCompute — ST7789 240x240 IPS Display pitfall](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-ST7789-240x240-IPS-Display-pitfall) — How to drive generic 7-pin IPS screens without a physical CS pin.
*   [uCompute2 — NeoPixel (WS2812B) Timing & Frequency Troubleshooting](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute2-%E2%80%94-NeoPixel-(WS2812B)-Timing-&-Frequency-Troubleshooting) — Understanding the 150 MHz ARM Cortex-M33 cache pipeline constraints and running clock-compensated diagnostic sweep scripts.
* [uCompute — ST7789 IPS Pitfall](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-ST7789-IPS-Pitfall) — Deep dive into the library and hardware register RGB/BGR patches.

### 🔌 Software Architecture & Communication Stacks
*   [Editing uCompute — AI Coding Assistants](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Editing-uCompute-%E2%80%94-AI-Coding-Assistants) — AI coding assistant (such as ChatGPT, Claude, or GitHub Copilot) to help you develop software for the uCompute Ecosystem
*   [uCompute — uComputeOS](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-uComputeOS) — Structural breakdown of the main graphical user interface runtime environment and runtime fault-tolerance layers.
*   [uCompute — Emulating a TTY Terminal](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-Emulating-a-TTY-Terminal) — Algorithmic explanation of the rolling log buffer (FIFO) and an object-oriented MicroPython class for scrolling SSD1306 displays.
*   [uCompute — Cross-Platform nRF24L01 Communication](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-Cross%E2%80%90Platform-nRF24L01-Communication) — Resolving the library discrepancies between MicroPython (Pico) and `pyrf24` (Raspberry Pi).
*   [uCompute — LoRa Multi-Tool Diagnostic](https://github.com/JPMichon/uCompute-Ecosystem/wiki/uCompute-%E2%80%94-LORA-Module) — Turn your handheld board into a portable RF diagnostic tool complete with a real-time graphical RSSI spectral histogram and a reliable dual-node ping framework.


### 🚀 Cool Coding Projects (Community & Showcase)

Put your MicroPython skills to the test! This section features interactive projects, retro-games, and practical scripts optimized for the uCompute hardware specifications and modules.

*   🕒 **[uCompute — NTP Analog Clock](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Cool-Coding-Projects-%E2%80%94-NTP-Analog-Clock)** — Turn your board into a luxury analog clock synced via internet NTP servers using raw AT communication layers (compatible with ESP-12F or ESP-01S modules).
*   🕹️ **[uCompute — Retro Arcade Breakout](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Cool-Coding-Projects-%E2%80%94-Breakout)** — A complete brick-breaker game leveraging hardware-accelerated double buffering, custom ADC resistor ladder input tracking, and piezoelectric sound effects.
*   💚 **[uCompute — NeoPixel Digital Rain](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Cool-Coding-Projects-%E2%80%94-ST7789-Digital-Rain)** — A procedural Matrix-style falling code animation designed for 8x8 addressable NeoPixel arrays driven through the onboard GP23 rail.
*   🦠 **[uCompute — Cellular Automata Game of Life](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Cool-Coding-Projects-%E2%80%94-Game-of-Life)** — A full-scale simulation of John Conway's mathematical cellular automation engine rendering structured matrix generations.
* 💚 **[uCompute — ST7789 Digital Rain](https://github.com/JPMichon/uCompute-Ecosystem/wiki/Cool-Coding-Projects-%E2%80%94-ST7789-Digital-Rain)** — A high-performance Matrix falling code animation leveraging framebuf2 double-buffering over SPI.

---

## ✍️ A Note on Creators & Documentation

* **Hardware, 3D Design & Assembly:** The entire **uCompute Ecosystem**—including all schematic captures, complex multi-layer PCB layouts, and the complete 3D mechanical modeling of the *uCompute Rover*—is entirely **my own original creation**, developed without any AI assistance. Furthermore, every single prototype and revision has been completely hand-assembled, using solder masks/stencils, and physically hand-soldered by myself on the workbench without external help.
* **Documentation & Language:** As a native French speaker, I wanted to ensure this ecosystem's documentation is accessible to as many makers, teachers, and developers as possible globally. To achieve this, I collaborated with an AI assistant solely to help translate, refine, and structure these wiki pages into clean, professional English.

If you spot any linguistic quirks, typos, or hardware documentation areas that could be written more naturally, please feel free to contribute or open a pull request! Your feedback is always welcome to help improve this project.

---

## 📜 Philosophy & License

This entire ecosystem is a non-commercial, hobbyist initiative born out of a personal challenge to blend classic embedded hardware principles with modern, powerful microcontrollers. Everything is open-source and shared under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license. Commercial distribution of bare PCBs, pre-assembled kits, or commercial derivatives is strictly prohibited without prior authorization.




