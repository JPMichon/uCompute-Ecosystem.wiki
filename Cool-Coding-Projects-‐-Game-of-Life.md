# 🦠 uCompute Simulation: John Conway's Game of Life

This project implements a high-performance cellular automaton simulation of the famous **Conway's Game of Life** optimized for the `uCompute V1.x` architecture. It features full-screen matrix computation, hardware double-buffering using an isolated RAM block, and customized color styling for cells and structural borders.
## 📸 Showcase
<video src="https://github.com/JPMichon/uCompute-Ecosystem/raw/main/Videos/GameofLife.webm" autoplay loop muted playsinline width="100%"></video>

*Figure: John Conway's Game of Life rendering an active cellular generation with custom contrast borders on the uCompute2 platform.*


## 🛠️ Hardware Mapping & Architecture Notes

*   **Bus SPI0 Fast-Driving Configuration:** The ST7789 display is driven down the `SPI0` line at a high-speed baudrate configuration of **`60,000,000 Hz`** to ensure fast frame transitions during neighbor calculations.
*   **Double-Buffered RAM Vectorization:** Computing rules for 900+ active cells dynamically requires robust state handling. This script computes grid matrices in memory and leverages `framebuf2.FrameBuffer` to push a smooth pixel block to the physical panel at once via `display.blit_buffer()`.
*   **Complete V1.x Board Definitions:** The script lists the complete peripheral pinout reference map for the `uCompute V1.x` control board (MicroSD, W5500 Ethernet, EEPROM, I2C, and UART rails).

## 💻 Source Code (`game_of_life.py`)

```python
from machine import I2C, UART, SPI, PWM, Pin
import st7789 as st7789
import time
import framebuf2
import utime
import random

# --- Pin Configuration for uCompute V1.x ---
_MicroSD_Detect = 7  # MicroSD presence detect (GP7)
_MicroSD_Select = 13  # MicroSD SPI Chip Select (GP13)
_W5500_Select = 8    # W5500 Ethernet SPI Chip Select (GP8)
_W5500_Reset = 10    # W5500 Ethernet Hardware Reset (GP10)
_SPI1_SCK = 14       # SPI1 Shared Clock
_SPI1_MOSI = 15      # SPI1 Shared MOSI
_SPI1_MISO = 12      # SPI1 Shared MISO
_ST7789_SCK = 2      # ST7789 Display Clock (GP2) SPI0
_ST7789_MOSI = 3     # ST7789 Display MOSI (GP3) SPI0
_ST7789_RESET = 4    # ST7789 Display Reset (GP4)
_ST7789_DC = 5       # ST7789 Display Data/Command Select (GP5)
_ST7789_BL = 6       # ST7789 Display Backlight Control (GP6)

_Led_System = 25     # Onboard system diagnostic status LED (GP25)
_I2C_SDA = 20        # I2C(0) Data Line (GP20)
_I2C_SCL = 21        # I2C(0) Clock Line (GP21)
_Buzzer = 11         # Piezo Buzzer PWM Output (GP11)
_NeoPixel = 23       # Addressable NeoPixel Interface (GP23)
_NeoPixel_nbr = 8    # Default volume of cascaded pixels
_EEPROM_ADDR = 0x50  # Onboard AT24C series EEPROM I2C Address
_Boutons = 26        # Analog Resistor Ladder Input Interface (GP26)
_UART = 0            # Default System Serial Bus
_TX_PIN = 0          # UART TX Pin (GP0)
_RX_PIN = 1          # UART RX Pin (GP1)
_BaudRate = 9600     # Default Peripheral Communication Baudrate

# Display Dimensions
screen_width = 240
screen_height = 240
screen_rotation = 1

# --- Hardware Initialization ---
System_LED = Pin(_Led_System, Pin.OUT)
MicroSD_Detect = Pin(_MicroSD_Detect, Pin.IN)
BTN_Analogue = machine.ADC(_Boutons) # Voltage divider tracking

# Setup high-speed SPI0 channel for immediate screen rendering flushes
spi = SPI(0, baudrate=60000000, polarity=1, phase=1, bits=8, firstbit=SPI.MSB, sck=Pin(_ST7789_SCK), mosi=Pin(_ST7789_MOSI))
display = st7789.ST7789(spi, screen_width, screen_height, reset=Pin(_ST7789_RESET, Pin.OUT), dc=Pin(_ST7789_DC, Pin.OUT), backlight=Pin(_ST7789_BL, Pin.OUT), rotation=screen_rotation)

# Initialize localized FrameBuffer
buffer_width = 240
buffer_height = 240
buffer = bytearray(buffer_width * buffer_height * 2)
fbuf = framebuf2.FrameBuffer(buffer, buffer_width, buffer_height, framebuf2.RGB565)
fbuf.fill(st7789.WHITE)

# --- Game of Life Parameters ---
WIDTH = screen_width       
HEIGHT = screen_height      
CELL_SIZE = 8              # Structural dimension footprint of individual cells
POPULATION_PERCENT = 12    # Target coverage of the initial randomized population
BACKGROUND_COLOR = st7789.BLACK
CELL_COLOR = st7789.BLUE
CELL_BORDER = st7789.PINK

# Grid Array Structure Map Initialization
BOARD_SIZE_X = int(WIDTH / CELL_SIZE)
BOARD_SIZE_Y = int(HEIGHT / CELL_SIZE)
BOARD_SURFACE = BOARD_SIZE_X * BOARD_SIZE_Y

board = []
for i in range(0, BOARD_SIZE_Y):
    line = []
    for j in range(0, BOARD_SIZE_X):
        line.append(0)
    board.append(line)
 
NUMBER_OF_CELLS = int((POPULATION_PERCENT) / 100 * BOARD_SURFACE)

# Populate the environment matrix array
for i in range(0, NUMBER_OF_CELLS):
    board[random.randint(0, BOARD_SIZE_Y - 1)][random.randint(0, BOARD_SIZE_X - 1)] = CELL_COLOR
 
# --- Core Animation Engine Loop ---
while True:
    fbuf.fill(BACKGROUND_COLOR) # Fast frame clear
    
    # Render the active cell matrix onto the buffer array
    for i in range(0, BOARD_SIZE_Y):
        for j in range(0, BOARD_SIZE_X):
            if board[i][j] != 0:
                fbuf.rect(j * CELL_SIZE, i * CELL_SIZE, CELL_SIZE, CELL_SIZE, board[i][j], True)  # Filled block
                fbuf.rect(j * CELL_SIZE, i * CELL_SIZE, CELL_SIZE, CELL_SIZE, CELL_BORDER, False) # Contrasting boundary edge
                
    display.blit_buffer(buffer, 0, 0, buffer_width, buffer_height)
    
    # Process neighbor analysis states for each element
    for i in range(0, BOARD_SIZE_Y):
        for j in range(0, BOARD_SIZE_X):
            number_neighbors = 0
            
            if i > 1 and j > 1 and board[i - 1][j - 1] != 0:
                number_neighbors += 1
            if i > 1 and board[i - 1][j] != 0:
                number_neighbors += 1
            if i > 1 and j < BOARD_SIZE_X - 1 and board[i - 1][j + 1] != 0:
                number_neighbors += 1
            if i < BOARD_SIZE_Y - 1 and j > 1 and board[i + 1][j - 1] != 0:
                number_neighbors += 1
            if i < BOARD_SIZE_Y - 1 and board[i + 1][j] != 0:
                number_neighbors += 1
            if i < BOARD_SIZE_Y - 1 and j < BOARD_SIZE_Y - 1 and board[i + 1][j + 1] != 0:
                number_neighbors += 1
            if j > 1 and board[i][j - 1] != 0:
                number_neighbors += 1
            if j < BOARD_SIZE_X - 1 and board[i][j + 1] != 0:
                number_neighbors += 1
            
            # Apply cellular automata state validation rules
            if board[i][j] != BACKGROUND_COLOR:
                # Underpopulation / Overpopulation checks
                if number_neighbors < 2 or number_neighbors > 3:
                    board[i][j] = 0
            else:
                # Reproduction check
                if number_neighbors == 3:
                    board[i][j] = CELL_COLOR
```
