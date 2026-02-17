<p>The ESP32 firmware is written in C++ using the Arduino framework and managed with PlatformIO. Flashing is done from your <strong>development machine</strong> — the Raspberry Pi connects to the ESP32 only as a serial client and is not involved in the flash process.</p>
<blockquote>
<p><strong>Prerequisites</strong></p>
<ul>
<li><a href="https://platformio.org/">PlatformIO</a> installed on your development machine (VS Code extension or CLI)</li>
<li>USB-C cable connected from your development machine to the ESP32 (data cable — not charge-only)</li>
<li>The repo cloned on your development machine</li>
</ul>
</blockquote>
<hr>
<h2>How It Works</h2>
<p>The firmware lives in <code>firmware/src/</code>. PlatformIO uses <code>platformio.ini</code> to know the board type, upload speed, and which libraries to include. When you run <code>pio run --target upload</code>, PlatformIO compiles the project and flashes the binary directly to the ESP32 over USB.</p>
<p>After a flash, the ESP32 resets automatically. The Pi daemon detects the reset (serial connection drops briefly), closes the port, and reopens it once the ESP32 finishes booting — no manual reconnection or daemon restart needed.</p>
<hr>
<h2>Firmware Source Files</h2>

File | Purpose
-- | --
firmware/src/main.cpp | Main program loop, PID controller, serial command parser, safety logic
firmware/src/pinControl.cpp / .h | HeaterControl and ExhaustFanControl hardware driver classes
firmware/src/tachometer.cpp / .h | RPM measurement from the exhaust fan tachometer pin
firmware/platformio.ini | Board config, upload baud rate, library dependencies


<hr>
<h2>Updating Only the Firmware (no hardware changes)</h2>
<p>If you're just tuning PID gains or adjusting limits without touching anything else, the quickest workflow is:</p>
<pre><code class="language-bash"># 1. Edit the constants in main.cpp
nano firmware/src/main.cpp

# 2. Unplug ESP32 from Pi, plug into dev machine, flash
cd firmware &amp;&amp; pio run --target upload

# 3. Verify via Serial Monitor, then reconnect to Pi
pio device monitor --baud 115200
# send PING, GET STATUS, Ctrl+C when done

# 4. Reconnect to Pi and confirm daemon picks it up
ssh pi@octopi.local "sudo journalctl -u enclosure-daemon -n 10 --no-pager"
</code></pre></body></html># Flashing the ESP32 Firmware

The ESP32 firmware is written in C++ using the Arduino framework and managed with PlatformIO. Flashing is done from your **development machine** — the Raspberry Pi connects to the ESP32 only as a serial client and is not involved in the flash process.

> **Prerequisites**
> - [[PlatformIO](https://platformio.org/)](https://platformio.org/) installed on your development machine (VS Code extension or CLI)
> - USB-C cable connected from your development machine to the ESP32 (data cable — not charge-only)
> - The repo cloned on your development machine

---

## How It Works

The firmware lives in `firmware/src/`. PlatformIO uses `platformio.ini` to know the board type, upload speed, and which libraries to include. When you run `pio run --target upload`, PlatformIO compiles the project and flashes the binary directly to the ESP32 over USB.

After a flash, the ESP32 resets automatically. The Pi daemon detects the reset (serial connection drops briefly), closes the port, and reopens it once the ESP32 finishes booting — no manual reconnection or daemon restart needed.

---

## Firmware Source Files

| File | Purpose |
|------|---------|
| `firmware/src/main.cpp` | Main program loop, PID controller, serial command parser, safety logic |
| `firmware/src/pinControl.cpp / .h` | `HeaterControl` and `ExhaustFanControl` hardware driver classes |
| `firmware/src/tachometer.cpp / .h` | RPM measurement from the exhaust fan tachometer pin |
| `firmware/platformio.ini` | Board config, upload baud rate, library dependencies |

> ⚠️ Always keep `platformio.ini` committed to the repo. It stores the board definition and library versions — without it, someone cloning the repo can't build the project without reconfiguring from scratch.

---

## Flashing Procedure

### Step 1 — Make your changes

Edit the relevant source file(s) in `firmware/src/`. Most changes will be in `main.cpp` — PID gains, safety limits, pin definitions, or command handling.

Key constants defined at the top of `main.cpp`:

```cpp
// Safety limits
#define MAX_TEMP_C        60.0    // Hard safety cutoff temperature
#define CONTROL_INTERVAL_MS 500  // PID loop rate

// PID gains
#define KP  25.0
#define KI   0.15
#define KD  40.0

// Output limits
#define OUTPUT_LIMIT       100.0
#define INTEGRAL_LIMIT      20.0
#define MIN_HEATER_OUTPUT    5.0
#define MIN_COOLING_OUTPUT  25.0
```

---

### Step 2 — Disconnect the ESP32 from the Pi

Unplug the USB cable between the **Pi and the ESP32**. This is important — you cannot flash the ESP32 while the Pi daemon has the serial port open.

> If you flash while the daemon still owns the port, PlatformIO will fail with a `could not open port` error.

---

### Step 3 — Connect the ESP32 to your development machine

Plug the ESP32 into your development machine via USB-C. Confirm the port is detected:

**macOS / Linux:**
```bash
ls /dev/tty.usb* /dev/ttyUSB*
```

**Windows:**
Check Device Manager under **Ports (COM & LPT)** — it should show a new COM port.

If nothing appears, the USB cable is charge-only or the CP210x/CH340 driver isn't installed on your machine.

---

### Step 4 — Build and flash

From the root of the repo, run:

```bash
cd firmware
pio run --target upload
```

PlatformIO will:
1. Compile all source files
2. Link the binary
3. Automatically detect the serial port
4. Upload the firmware and reset the ESP32

Successful output ends with something like:

```
Writing at 0x00010000... (100 %)
Wrote XXXXXX bytes (XXXXXX compressed) at 0x00010000 in X.X seconds
Hash of data verified.
Leaving...
Hard resetting via RTS pin...
```

If the upload fails with `A fatal error occurred: Could not open /dev/ttyUSB0`, confirm no other application has the port open and retry.

---

### Step 5 — Verify the firmware via Serial Monitor (optional but recommended)

Before reconnecting to the Pi, confirm the new firmware is running correctly. Open the PlatformIO Serial Monitor:

```bash
pio device monitor --baud 115200
```

On boot you should see:
```
OK READY
```

Send a quick health check:
```
PING
```

Expected response:
```
OK PONG
```

Send a status request:
```
GET STATUS
```

Expected response:
```
OK TEMP 24.60 RPM 0 HEATER 0.0 EXHAUST 0.0 SETPOINT 25.0 MODE OFF CONTROL 0 SAFETY 0
```

Press `Ctrl+C` to close the Serial Monitor before reconnecting to the Pi.

> ⚠️ The Serial Monitor must be closed before reconnecting the ESP32 to the Pi. If it's still open, the Pi daemon will fail to open the port.

---

### Step 6 — Reconnect the ESP32 to the Pi

Unplug the USB-C from your development machine and reconnect it to the Pi's USB port.

The Pi daemon detects the new connection automatically:
- If the daemon is running, it will reopen `/dev/ttyUSB0` and resume polling within a few seconds — no restart needed.
- Confirm it reconnected cleanly:

```bash
sudo journalctl -u enclosure-daemon -f
```

You should see:
```
[serial] Opened /dev/ttyUSB0
[daemon] ESP responded: @1 OK PONG
[poll] reply: @2 OK TEMP 24.60 RPM 0 ...
```

---

## Common Flash Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `could not open port /dev/ttyUSB0: Permission denied` | Port owned by the Pi daemon or another process | Disconnect from Pi first; close Serial Monitor |
| `could not open port: No such file or directory` | ESP32 not detected by the development machine | Try a different USB cable or port; check driver |
| `A fatal error occurred: Failed to connect to ESP32` | ESP32 not in bootloader mode | Hold the BOOT button on the ESP32 while running the upload command, release once upload starts |
| `Compilation error` | Syntax error in source files | Read the PlatformIO error output — it shows the exact file and line number |
| `Hash of data verified` then `Hard resetting` — but ESP32 doesn't boot | Power issue or corrupted flash | Re-flash; if persistent, try `pio run --target erase` first |

---

## Updating Only the Firmware (no hardware changes)

If you're just tuning PID gains or adjusting limits without touching anything else, the quickest workflow is:

```bash
# 1. Edit the constants in main.cpp
nano firmware/src/main.cpp

# 2. Unplug ESP32 from Pi, plug into dev machine, flash
cd firmware && pio run --target upload

# 3. Verify via Serial Monitor, then reconnect to Pi
pio device monitor --baud 115200
# send PING, GET STATUS, Ctrl+C when done

# 4. Reconnect to Pi and confirm daemon picks it up
ssh pi@octopi.local "sudo journalctl -u enclosure-daemon -n 10 --no-pager"
```