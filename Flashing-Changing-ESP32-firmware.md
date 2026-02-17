# Flashing / Changing ESP32 firmware

Make changes in `firmware/src/main.cpp`, then build the project and connect your development machine to the ESP via a USB-C. Then from your development machine run:

```bash
pio run --target upload
```
The Pi daemon will automatically reconnect to the ESP32 after it resets from the flash.
