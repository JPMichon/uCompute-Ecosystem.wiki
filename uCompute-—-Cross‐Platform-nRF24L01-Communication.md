# 📡 Cross-Platform nRF24L01 Communication: MicroPython (Pico) to Python 3 (Raspberry Pi)

Establishing a reliable wireless connection between a **Raspberry Pi Pico (MicroPython)** and a standard **Raspberry Pi (Python 3)** using **nRF24L01+** modules requires aligning radio configurations on both sides to prevent packet loss.

---

## ⚡ Crucial Hardware Requirement: Power Stability

The nRF24L01+ module is **extremely sensitive to voltage ripples and power supply fluctuations**. During transmission bursts, it draws sudden spikes of current that regular microcontrôleur 3.3V rails often fail to stabilize, leading to silent packet loss or hardware freezes.

*   **The Golden Rule:** Always solder or connect a **10µF to 100µF decoupling capacitor** (electrolytic or tantalum) directly across the `VCC` and `GND` pins of the nRF24L01+ module.
*   Keep the capacitor leads as short as possible to effectively absorb high-frequency electrical noise.
*   Ensure you are powering the module from a dedicated, clean 3.3V source (do not mix it with noisy high-current motor lines).

---

## 🧠 Core Alignment Principles

1. **Static Payloads:** Disable dynamic payloads and enforce a rigid, identical size (e.g., `20 bytes`).
2. **Swapped Pipe Addresses:** Swap write and read pipe addresses between transmitter and receiver.
3. **Identical Air Parameters:** Match data rate (`1 Mbps`) and CRC length (`16-bit`).
4. **Data Sanitization:** Strip null bytes (`\x00`) during string decoding on the receiver.

---

## 📊 Hardware & Software Sync Summary

| Parameter / Register | 💻 Sender: Pi Pico (MicroPython) | ⚙️ Receiver: Raspberry Pi 3B (Python 3) |
| :--- | :--- | :--- |
| **Library Used** | `nrf24l01.py` (Pure MicroPython) | `pyrf24` (C++ Compiled Wrapper) |
| **Payload Size** | `20` (Fixed Bytes) | `20` (Fixed Bytes) |
| **Data Rate** | `1 Mbps` (`0x00`) | `rf24_datarate_e.RF24_1MBPS` |
| **CRC Length** | Native 16-bit | `rf24_crclength_e.RF24_CRC_16` |
| **Dynamic Payloads** | Disabled | `nrf.dynamic_payloads = False` |
| **Auto-ACK** | Enabled by default | `nrf.set_auto_ack(True)` |

---

## 💻 1. Transmitter Code (Pi Pico — MicroPython)

```python
from nrf24l01 import NRF24L01
from machine import SPI, Pin
import utime

_SPI1_SCK = 14
_SPI1_MOSI = 15
_SPI1_MISO = 12
_NRF_24L01_CSN = 8
_NRF_24L01_CE = 10

payload_size = 20
channel = 1

send_pipe = b"\xe1\xf0\xf0\xf0\xf0"
receive_pipe = b"\xd2\xf0\xf0\xf0\xf0"

csn = Pin(_NRF_24L01_CSN, mode=Pin.OUT, value=1)
ce = Pin(_NRF_24L01_CE, mode=Pin.OUT, value=0)
spi = SPI(1, baudrate=20000000, sck=Pin(_SPI1_SCK), mosi=Pin(_SPI1_MOSI), miso=Pin(_SPI1_MISO))

nrf = NRF24L01(spi, csn, ce, channel=channel, payload_size=payload_size)
nrf.set_power_speed(0x06, 0x00)

nrf.open_tx_pipe(send_pipe)
nrf.open_rx_pipe(1, receive_pipe)

def send_message(nrf_device, msg):
    full_msg = msg + "\n"
    nrf_device.stop_listening()
    try:
        nrf_device.send(full_msg.encode('utf-8'))
        print("Sent successfully:", msg)
    except OSError:
        print("Transmission failed / No ACK received")
    nrf_device.start_listening()

while True:
    send_message(nrf, "Hello")
    utime.sleep(0.1)
    send_message(nrf, "Test")
    utime.sleep(0.5)
```

---

## ⚙️ 2. Receiver Code (Raspberry Pi — Python 3)

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import time
from pyrf24 import RF24, RF24_PA_MAX, rf24_datarate_e, rf24_crclength_e
import RPi.GPIO as GPIO

_NRF_24L01_CE = 22
_NRF_24L01_CSN = 0

payload_size = 20
channel = 1

send_pipe = b"\xd2\xf0\xf0\xf0\xf0"
receive_pipe = b"\xe1\xf0\xf0\xf0\xf0"

GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)

nrf = RF24(_NRF_24L01_CE, _NRF_24L01_CSN)

if not nrf.begin():
    raise RuntimeError("nRF24L01 hardware not responding. Check your wiring.")

nrf.payload_size = payload_size
nrf.channel = channel
nrf.data_rate = rf24_datarate_e.RF24_1MBPS
nrf.pa_level = RF24_PA_MAX
nrf.crc_length = rf24_crclength_e.RF24_CRC_16
nrf.set_retries(6, 8)
nrf.set_auto_ack(True)
nrf.dynamic_payloads = False

nrf.stop_listening()
nrf.open_rx_pipe(1, receive_pipe)
nrf.start_listening()

print("Listening for incoming messages...")

try:
    while True:
        if nrf.available():
            while nrf.available():
                package = nrf.read(nrf.payload_size)
                if package:
                    try:
                        msg = package.decode('utf-8', errors='ignore').replace('\x00', '')
                        clean_msg = msg.strip(" \n\(\r\\)t")
                        if len(clean_msg) > 0:
                            print("Message Received:", clean_msg)
                    except Exception as decoding_error:
                        print("Packet decoding error:", decoding_error)
        time.sleep(0.005)
except KeyboardInterrupt:
    print("\nStopping receiver.")
    GPIO.cleanup()
```

---

## 🛠 Troubleshooting Common Issues

* **`RuntimeError: nRF24L01 hardware not responding`:** Ensure SPI is enabled on the Raspberry Pi via `raspi-config` and verify pin mappings.
* **No messages displayed on the Pi despite successful transmission:** Verify that `nrf.read()` matches `nrf.payload_size`.
* **Corrupted or shifting characters:** Use `struct.pack()` and `struct.unpack()` for precise binary mapping when transmitting structured data.
