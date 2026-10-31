# 📺 ST7789 240x240 IPS Display Configuration & Hardware Subtleties

Integrating 1.3-inch 240x240 IPS color displays based on the **ST7789** controller (such as the **GMT130-V1.0** or **M130T**) into the **uCompute** ecosystem introduces unique hardware and software synchronization challenges. 

This page covers how to properly drive these 7-pin modules without a physical Chip Select (CS) line and how to address common initialization hurdles.

---

## 🔌 Hardware Wiring & Pin Mapping

Standard generic 240x240 panels optimize pin counts by exposing only 7 pins, removing the traditional SPI Chip Select (`CS`) line. 

Our standardized **uCompute Hardware Layout (LCD1)** uses 5 consecutive microcontroller GPIOs (GPIO3 to GPIO7) on the SPI0 bus:

| LCD1 Pin | Label | Microcontroller GPIO | Description |
| :--- | :--- | :--- | :--- |
| **1** | `GND` | `GND` | Ground Reference |
| **2** | `VCC` | `3V3` | Power Supply (3.3V) |
| **3** | `SCL` | **GPIO3** | SPI0 Clock (`SCK`) |
| **4** | `SDA` | **GPIO4** | SPI0 Data Out (`MOSI`) |
| **5** | `RES` | **GPIO5** | Hardware Reset Pin (`RESET`) |
| **6** | `DC` | **GPIO6** | Data / Command Selection (`DC`) |
| **7** | `BL` | **GPIO7** | Backlight Control (PWM/Digital) |

---

## 🧠 The Missing CS Pin & The Polarity Trap

Because the `CS` pin is physically missing from the module connector, **the display's internal CS line is permanently hardwired to Ground (GND)**. This means the ST7789 is constantly listening to the SPI bus, making it highly sensitive to electrical noise or floating states when the microcontroller boots or idles.

### The Solution: SPI Mode 3 (`polarity=1`)
*   **The Problem:** If you initialize the SPI bus using MicroPython's default Mode 0 (`polarity=0, phase=0`), the clock line resets to a low state. The ST7789 interprets this initial state transition as an incoming data bit, immediately shifting the entire command byte alignment and resulting in a permanent **black screen**.
*   **The Fix:** You must force the SPI peripheral to **Mode 3 (`polarity=1, phase=1`)**. This holds the Clock line (`SCL` / GPIO3) High during idle states, preventing the display from picking up parasitic bit transitions.

---

## 📝 MicroPython Drivers Comparison

Depending on the specific factory revision of your panel, you may need to adjust initialization variables:

### 1. GMT130-V1.0 (Goldmorning Layout)
Requires a strict Mode 3 SPI initialization. If you notice a clean display but with a shifted image, you may need to apply an internal frame buffer offset (typically `x_start=0, y_start=80` or vice-versa) since the ST7789 chip is natively built for 320x240 grids but driving a smaller 240x240 panel.

### 2. M130T-240x240-RGB-7-V1.1
This alternative panel revision often utilizes the updated ST7789V3 silicon wrapper, which might require shifting back to `polarity=0` depending on the manufacturer's logic layer integration.

### Code Initialization Blueprint (`russhughes` / Native Drivers)

```python
from machine import SPI, Pin
import st7789

# Initialize SPI0 with strict Polarity=1 / Mode 3 for GMT130 stability
spi = SPI(0, 
          baudrate=31250000, 
          sck=Pin(3), 
          mosi=Pin(4), 
          miso=None) # Display is Write-Only

# Instantiate the display structure
display = st7789.ST7789(
    spi,
    240,
    240,
    reset=Pin(5, Pin.OUT),
    dc=Pin(6, Pin.OUT),
    backlight=Pin(7, Pin.OUT),
    rotation=0
)

# Optional: If you experience shifted text or artifacts on the edges:
# display.init() or pass offsets: x_start=0, y_start=80
```

---

## 🎛️ Understanding the `DC` Pin

Since the `CS` pin cannot act as a frame boundary, the code relies heavily on the **`DC` (Data/Command)** line connected to **GPIO6**:
*   **`DC = 0` (Low):** Tells the screen that incoming SPI bytes are configuration parameters (e.g., waking from sleep, setting color configurations).
*   **`DC = 1` (High):** Tells the screen that incoming bytes are raw pixel colors to map onto the matrix array grid.

---

## 🎓 Educational Focus for STEM Classes
This specific implementation provides an excellent case study for Fablabs and computer engineering courses:
*   It demonstrates how to diagnose bus synchronization failures using an oscilloscope.
*   It highlights how **software configurations (SPI modes)** can mitigate or solve physical layout compromises (omitting a hardware pin).
