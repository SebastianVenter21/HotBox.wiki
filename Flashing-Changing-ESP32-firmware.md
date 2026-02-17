## Procedure to flash / change ESP32 firmware:
### Step 1:

- Make changes in `firmware/src/main.cpp`, then build the project and connect your development machine to the ESP via a USB-C.

### Step 2:

- Then from your development machine run:
```bash
pio run --target upload
```

### Step 3:

- Reconnect the serial communication between the PI and ESP32 controllers.

The Pi daemon will automatically reconnect to the ESP32 after it resets from the flash.
