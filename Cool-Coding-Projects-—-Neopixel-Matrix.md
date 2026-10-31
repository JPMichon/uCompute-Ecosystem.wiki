# 💚 NeoPixel Matrix: Digital Rain Animation

Bring the iconic "Matrix Digital Rain" falling code effect to life on an 8x8 NeoPixel RGB LED matrix. This project demonstrates real-time procedural animations, randomized columnar drop indexing, and progressive color-fading trails calculated using low-latency memory manipulations.

## 🛠️ Hardware Subtleties & Performance Controls

*   **Integrated NeoPixel Rail (GP23):** The `uCompute` ecosystem routes its physical NeoPixel interface directly to **GP23**, allowing seamless single-line data control.
*   **150 MHz Bus Pipeline Cache Pitfalls:** When driving arrays of addressable WS2812B LEDs, precision timing is everything. This script uses well-tuned delays (`time.sleep_ms`) to allow steady latch times on the data line without triggering pipeline cache desynchronization on the Pico's ARM Cortex-M33 architecture.
*   **Color Profile Configuration:** The script implements custom RGB tuples utilizing the **GRB** standard encoding layout to accurately output distinct brightness shades.

## 💻 Source Code (`matrix_rain.py`)

```python
import machine, time
from random import random, seed, randint
from Neopixel import Neopixel

# --- Configuration ---
_NeoPixel = 23 # Integrated NeoPixel interface pin (GP23) can be changed depending your hardware

PIXEL_WIDTH = 8
PIXEL_HEIGHT = 8
Matrix = [[0 for j in range(PIXEL_WIDTH + 1)]for i in range(PIXEL_HEIGHT + 1)]
NUM_LEDS = PIXEL_WIDTH * PIXEL_HEIGHT # Total matrix array volume

# --- Initialize NeoPixel ---
# Initialized using standard GRB pixel layout string formatting
stripe = Neopixel(NUM_LEDS, 1 , _NeoPixel, "GRB")

# --- Define Colors (Matrix Green Shades) ---
GREEN_BRIGHT = (0, 80, 0)
GREEN_FADE = (0, 20, 0)
GREEN_DIM = (0, 10, 0)
BLACK = (0, 0, 0)

# --- Main Runtime Loop ---
random_number = randint(0, PIXEL_WIDTH-1)
offset = (random_number * 8)

while True:
    # --- Animation Function ---
    for i in range(PIXEL_HEIGHT):
        # Set a bright LED for the falling "drop" head
        # Fade previous LEDs sequentially to generate realistic trail physics
        if i > 1:
            stripe[(i + offset) - 1] = GREEN_FADE
        if i > 2:
            stripe[(i + offset) - 1] = GREEN_FADE
            stripe[(i + offset) - 2] = GREEN_DIM
            
        stripe[i + offset] = GREEN_BRIGHT
        stripe.show()       # Flush bytearray stream to physical LEDs
        time.sleep_ms(20)   # Adjust speed parameters

        # Clear the tail behind the drop to prevent lingering frame noise
        if i > 0:
            stripe[(i + offset) - 1] = BLACK       
            stripe[i + offset] = BLACK
        if i > 1:
            stripe[(i + offset) - 2] = BLACK
            stripe[(i + offset) - 1] = BLACK       
            stripe[i + offset] = BLACK            
            
        stripe.show()       # Refresh the hardware state update
        
    # Pick a random column offset for the next falling stream
    random_number = randint(0, PIXEL_WIDTH - 1)
    offset = (random_number * 8)
```
