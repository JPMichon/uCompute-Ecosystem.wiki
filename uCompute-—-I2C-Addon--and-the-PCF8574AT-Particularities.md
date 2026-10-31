# 🔌 Extension Module: RetroPico I2C Addon (v1.1)

The RetroPico I2C Addon is an optional second PCB connecting directly to the main I2C port to enrich the user interface.

---

## 🧭 Module Features & I2C Addresses
*   **Visual & Storage:** Supports an SSD1306 OLED display (`0x3C`) and an AT24Cxxx EEPROM (`0x51`).
*   **Inputs & Daisy Chaining:** Uses a PCF8574AT expander (`0x20`) for 3 push buttons (`BTN1`, `BTN2`, `BTN3`), features a WRITE jumper for EEPROM protection, and includes fuse-protected I/O ports for daisy chaining.

## 🛠 Prototyping Header (H1)
An 8-pin header broken out from the PCF8574AT allows hardware expansion: Pins 1-4 handle address/GND, Pins 5-7 provide free I/Os (`P0`-`P2`), and Pin 8 (`P3`) drives the status LED.

## ⚙️ Python Functions & Code
The module utilizes specific Python functions for polling and control. You can find the full code blocks, including `WaitAddonBTN()`, `Read_Keys()`, and `flash_led_P7()`, in the provided reference.

---

## 📊 Module I2C Address Table

| Device | Address |
| :--- | :---: |
| **SSD1306** | `0x3C` |
| **AT24Cxxx** | `0x51` |
| **PCF8574AT** | `0x20` |

---

## 🛠 Prototyping Header (H1)

The board features a dedicated **8-pin prototyping header (H1)** broken out directly from the PCF8574AT pin expander. This allows for external hardware expansion and custom prototyping without altering the main board routing.

### Pinout Mapping:
*   **Pin 1-4:** Connected to the PCF8574AT address pins (`A0`, `A1`, `A2`) and `GND`.
*   **Pin 5-7:** Routed straight to the unused/available I/O pins of the expander: **`P0`**, **`P1`**, and **`P2`**.
*   **Pin 8:** Connected to **`P3`**, which also drives the status indicator LED through a 2kΩ current-limiting resistor (`R3`).

### Prototyping Applications:
*   **Hardware Reconfigurations:** You can use external jumpers on Pins 1-3 to dynamically tie `A0`, `A1`, or `A2` to ground to alter the I2C address if needed.
*   **Custom I/O Extension:** Pins 5, 6, and 7 provide three completely free quasi-bidirectional digital I/Os (`P0`-`P2`) to connect external sensors, relays, or diagnostic tools.
*   **Visual Debugging Output:** Pin 8 (`P3`) can be sampled to read or toggle the onboard indicator LED state externally.

---

## ⚙️ Input Configuration & Button Polling

The PCF8574AT features **quasi-bidirectional** I/Os. To use the pins connected to the buttons in **read (input) mode**, it is mandatory to write a logical `1` (`HIGH`) to them beforehand. This releases the internal transistor and enables the weak internal pull-up.

The following Python function configures the input pins for `BTN1`, `BTN2`, and `BTN3` (pins P4, P5, and P6) and continuously polls them until a press event occurs:

```python
def WaitAddonBTN():
    pcf = PCF8574(i2c, address=_PCF8574AT)
    # Étape essentielle pour le PCF8574 : écrire des '1' sur les broches en entrée
    # pour activer leur fonctionnement en lecture / pull-up interne.
    # Masque pour isoler les broches P4, P5, P6
    # P4 = 1<<4 (0x10), P5 = 1<<5 (0x20), P6 = 1<<6 (0x40) -> Total = 0x70
    pcf.port = 0x70 # activation des pins pour les boutons
    while True:
        P4 = pcf.pin(4)
        P5 = pcf.pin(5)
        P6 = pcf.pin(6)
        # Les boutons force la pin a 0 (False) par defaut, ils sont a 1 (True)
        if not P4 or not P5 or not P6:
            print("Bouton détecté ! [" + str(P6)+str(P5)+str(P4)+"]") # affichage du status des boutons
            play_level_up()
            break # On sort de la boucle pour continuer le script
        utime.sleep(.2)
```

---
### 1. Button Status Reader

The following Python function checks the status of pins P4, P5, and P6 and returns the active key string (Active-low configuration - GND):

```python
def Read_Keys():
    pcf = PCF8574(i2c, address=_PCF8574AT)
    # Étape essentielle pour le PCF8574 : écrire des '1' sur les broches en entrée
    # pour activer leur fonctionnement en lecture / pull-up interne.
    # Masque pour isoler les broches P4, P5, P6 (0x70)
    pcf.port = 0x70 
    
    _KeyPress = 'null'
    
    # Lecture des états des broches (0 = Pressé, 1 = Relâché)
    if not pcf.pin(4):   # Si P4 est à 0 (GND)
        _KeyPress = 'down'
    elif not pcf.pin(5): # Si P5 est à 0 (GND)
        _KeyPress = 'select'
    elif not pcf.pin(6): # Si P6 est à 0 (GND)
        _KeyPress = 'up'
        
    return _KeyPress
```
---

## 💡 Output Control: LED Blinking

The following Python function demonstrates how to control an output pin on the PCF8574AT, specifically driving a LED connected to pin P7 by toggling its state inside a timed loop:

```python
def flash_led_P7():
    pcf = PCF8574(i2c, address=_PCF8574AT)
    pcf.pin(7, 0) # Allume (ou éteint selon le câblage de la LED)
    for i in range(20):
        pcf.toggle(7)
        utime.sleep(.2)
```
