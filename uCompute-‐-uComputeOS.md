## 💾 Software Section: uComputeOS

The board runs **uComputeOS**, a mini embedded operating system written in MicroPython.

### Hardware dependencies to include (`lib/` folder):
* **LCD Screen Version:** `st7789py.py`, `framebuf2.py`, `vga1_8x8.py`, `vga2_bold_16x16.py`
* **OLED Screen Version:** `ssd1306.py`
* **Common Storage:** `sdcard.py`

### Major features of uComputeOS:
1. **Splash Screen:** Displays system information (`os.uname`), firmware version, as well as total and free Flash space calculated live.
2. **File Manager (FileManager):** Dynamically detects at boot if a Micro SD card is present. The user selects their root storage space (`FLASH` or `SD`).
3. **Navigation & Selection:** Visual interface navigable using the analog button (`Up`, `Down`, `Select`). A triangle-shaped cursor points to the selected script.
4. **Dynamic Execution (`EXEC`):** Allows opening any user `.py` file present on the storage medium and executing it on the fly. In case of a code error, uComputeOS captures the exception and displays a red error screen without crashing the board.
5. **Inter-Storage Copying (`CP>SD` / `CP>\`):** Integrates a block-based copy function (512 bytes) allowing scripts to be transferred from the internal Flash memory to the SD card (and vice versa) directly from the hardware interface.

### ⚙️ Automatic Execution at Boot (Configuration in `main.py`)

For the graphical interface (**uComputeOS**) to launch automatically upon powering up the board without requiring a computer, you must register it as the main script:

1. **Select the version** of the code corresponding to your hardware configuration (ST7789 LCD Screen Version or SSD1306 OLED Screen Version).
2. **Rename the chosen file** to **`main.py`**.
3. **Transfer it to the root** of the RP2040's internal Flash memory (and not in the `lib/` folder) using your IDE (such as Thonny).
4. **Ensure** that all required dependencies (`sdcard.py`, screen drivers, and fonts) are present in the `/lib` folder of the internal memory.

On the next reboot or power cycle, the MicroPython firmware will natively look for the `main.py` file and instantly boot the GUI on the screen.