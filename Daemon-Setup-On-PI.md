<html><head></head><body><h1>Pi Daemon Setup</h1>
<p>The Pi daemon (<code>enclosure_daemon.py</code>) is a Flask HTTP server that runs permanently in the background on the Raspberry Pi. It owns the USB serial connection to the ESP32 exclusively, and exposes a local HTTP API on port 8070 that the <a href="https://claude.ai/chat/OctoPrint-Plugin-Setup">OctoPrint plugin</a> talks to.</p>
<blockquote>
<p><strong>Prerequisites</strong></p>
<ul>
<li>Raspberry Pi running OctoPi with SSH enabled</li>
<li>ESP32 flashed with the HotBox firmware and connected via USB</li>
<li>The repo cloned on your development machine</li>
</ul>
</blockquote>
<hr>
<h2>How It Works</h2>
<p>The daemon is the middleman between OctoPrint and the ESP32. Nothing else talks to the serial port directly.</p>
<pre><code>OctoPrint Plugin
   │  HTTP  →  127.0.0.1:8070
   ▼
Pi Daemon  (enclosure_daemon.py)
   │  USB Serial  →  /dev/ttyUSB0  @  115200 baud
   ▼
ESP32
</code></pre>
<h3>Startup sequence</h3>
<ol>
<li><code>connect_serial()</code> opens <code>/dev/ttyUSB0</code> and sends <code>PING</code> commands until the ESP32 responds. Retries indefinitely — this handles the Pi booting faster than the ESP32 initialises.</li>
<li>A background thread starts running <code>poller()</code>, which sends <code>GET STATUS</code> to the ESP32 every 2 seconds and caches the result.</li>
<li>The Flask HTTP server starts on <code>127.0.0.1:8070</code> and begins accepting requests.</li>
</ol>
<h3>Why a background poller?</h3>
<p>Rather than hitting the serial port on every HTTP request (slow, and risks contention), the poller keeps a fresh <code>_last_status</code> snapshot in memory. When the OctoPrint plugin calls <code>GET /status</code>, the cached value is returned instantly — no serial I/O required.</p>
<h3>Serial locking</h3>
<p>A <code>threading.Lock()</code> wraps every serial read/write. This prevents the background poller and an incoming HTTP request from both trying to write to the serial port simultaneously, which would corrupt the data stream.</p>
<h3>Reconnection handling</h3>
<p>If the serial port drops (ESP32 reset, USB cable glitch), the daemon:</p>
<ol>
<li>Detects the failure on the next write or read attempt</li>
<li>Forcefully closes and discards the broken port handle</li>
<li>Backs off for 3 seconds before retrying</li>
<li>Reopens <code>/dev/ttyUSB0</code> automatically on the next command</li>
</ol>
<p>No reboot required — the daemon is self-healing.</p>
<hr>
<h2>Installation</h2>
<h3>Step 1 — SSH into the Pi</h3>
<p>Run this on your computer:</p>
<pre><code class="language-bash">ssh pi@octopi.local
</code></pre>
<p>Enter the Pi's password when prompted (default: <code>raspberry</code> unless changed).</p>
<hr>
<h3>Step 2 — Create the daemon directory and virtual environment</h3>
<p>On the Pi, create a dedicated folder and an isolated Python environment for the daemon:</p>
<pre><code class="language-bash">mkdir -p ~/enclosure_daemon
python3 -m venv ~/enclosure_daemon/venv
</code></pre>
<p><strong>Why a virtual environment?</strong>
OctoPi manages its own Python environment separately. Installing packages into the system Python risks breaking OctoPrint. A venv keeps the daemon's dependencies (<code>flask</code>, <code>pyserial</code>) fully isolated.</p>
<hr>
<h3>Step 3 — Install dependencies</h3>
<p>Activate the venv and install the required packages:</p>
<pre><code class="language-bash">source ~/enclosure_daemon/venv/bin/activate
pip install --upgrade pip
pip install flask pyserial
deactivate
</code></pre>
<p>Verify the packages installed correctly:</p>
<pre><code class="language-bash">~/enclosure_daemon/venv/bin/pip list | grep -E "Flask|pyserial"
</code></pre>
<p>Expected output:</p>
<pre><code>Flask       3.x.x
pyserial    3.x.x
</code></pre>
<hr>
<h3>Step 4 — Copy the daemon script to the Pi</h3>
<p><strong>Option A — Recommended: copy from your computer via <code>scp</code></strong></p>
<p>Run this on your computer (not inside SSH):</p>
<pre><code class="language-bash">scp daemon/enclosure_daemon.py pi@octopi.local:/home/pi/enclosure_daemon/
</code></pre>
<p><strong>Option B — Edit directly on the Pi</strong></p>
<p>If you don't have the repo on your computer, SSH in and create the file manually:</p>
<pre><code class="language-bash">nano ~/enclosure_daemon/enclosure_daemon.py
</code></pre>
<p>In nano:</p>
<ul>
<li>Paste the daemon code</li>
<li><code>Ctrl+O</code> then <code>Enter</code> to save</li>
<li><code>Ctrl+X</code> to exit</li>
</ul>
<hr>
<h3>Step 5 — Verify the file is in place</h3>
<pre><code class="language-bash">ls -lh ~/enclosure_daemon/
</code></pre>
<p>Expected output:</p>
<pre><code>drwxr-xr-x  enclosure_daemon/
├── enclosure_daemon.py
└── venv/
</code></pre>
<hr>
<h3>Step 6 — Test-run the daemon manually</h3>
<p>Before setting it up as a service, do a quick sanity check by running it directly. Make sure the ESP32 is plugged into the Pi via USB first.</p>
<pre><code class="language-bash">source ~/enclosure_daemon/venv/bin/activate
python3 ~/enclosure_daemon/enclosure_daemon.py
</code></pre>
<p>You should see:</p>
<pre><code>[daemon] Waiting for ESP32...
[serial] Opened /dev/ttyUSB0
[daemon] Connected to /dev/ttyUSB0 at 115200
[daemon] ESP responded: @1 OK PONG
Enclosure daemon running on port 8070...
 * Running on http://127.0.0.1:8070
[poll] reply: @2 OK TEMP 24.60 RPM 0 HEATER 0.0 ...
</code></pre>
<p>With the daemon still running, open a second SSH session and test the HTTP API:</p>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "ok": true,
  "parsed": {
    "TEMP": "24.60",
    "RPM": "0",
    "HEATER": "0.0",
    "EXHAUST": "0.0",
    "SETPOINT": "25.0",
    "MODE": "OFF",
    "CONTROL": "0",
    "SAFETY": "0"
  },
  "raw": "@2 OK TEMP 24.60 RPM 0 ...",
  "ts": 1771245866.52,
  "error": ""
}
</code></pre>
<p>If this works, press <code>Ctrl+C</code> to stop the manual run and proceed to the systemd setup below.</p>
<p><strong>If <code>/dev/ttyUSB0</code> not found:</strong></p>
<pre><code class="language-bash">ls /dev/ttyUSB*
</code></pre>
<p>If nothing shows, the ESP32 isn't being detected. Try a different USB cable or port, or check that the CP210x/CH340 driver is available on the Pi.</p>
<hr>
<h2>Systemd Service Setup</h2>
<p>Running the daemon manually only lasts until you close the SSH session. The systemd service makes it run permanently in the background and restart automatically if it ever crashes.</p>
<hr>
<h3>Step 1 — Copy the service file to the Pi</h3>
<p>From your computer (not inside SSH):</p>
<pre><code class="language-bash">scp systemd/enclosure-daemon.service pi@octopi.local:/tmp/
</code></pre>
<hr>
<h3>Step 2 — Move the service file into systemd</h3>
<p>SSH into the Pi if you aren't already connected:</p>
<pre><code class="language-bash">ssh pi@octopi.local
</code></pre>
<p>Move the file into the systemd directory (requires sudo):</p>
<pre><code class="language-bash">sudo mv /tmp/enclosure-daemon.service /etc/systemd/system/
</code></pre>
<p>Verify it landed correctly:</p>
<pre><code class="language-bash">cat /etc/systemd/system/enclosure-daemon.service
</code></pre>
<p>You should see the full service file contents with the <code>[Unit]</code>, <code>[Service]</code>, and <code>[Install]</code> sections.</p>
<hr>
<h3>Step 3 — Reload systemd</h3>
<p>After adding any new service file, systemd must be told to re-read its configuration:</p>
<pre><code class="language-bash">sudo systemctl daemon-reload
</code></pre>
<blockquote>
<p>Always run this after creating or editing a <code>.service</code> file — without it, systemd uses the old (or non-existent) version.</p>
</blockquote>
<hr>
<h3>Step 4 — Enable the service</h3>
<p>Enable the daemon so it starts automatically on every boot:</p>
<pre><code class="language-bash">sudo systemctl enable enclosure-daemon
</code></pre>
<p>Expected output:</p>
<pre><code>Created symlink /etc/systemd/system/multi-user.target.wants/enclosure-daemon.service
  → /etc/systemd/system/enclosure-daemon.service.
</code></pre>
<hr>
<h3>Step 5 — Start the daemon now</h3>
<p>Enable only registers it for future boots. Start it immediately with:</p>
<pre><code class="language-bash">sudo systemctl start enclosure-daemon
</code></pre>
<hr>
<h3>Step 6 — Verify the service is running</h3>
<pre><code class="language-bash">sudo systemctl status enclosure-daemon --no-pager
</code></pre>
<p>You should see:</p>
<pre><code>● enclosure-daemon.service - ESP32 Enclosure Daemon
     Loaded: loaded (/etc/systemd/system/enclosure-daemon.service; enabled)
     Active: active (running) since ...
   Main PID: XXXX (python)
</code></pre>
<p>The key lines to check:</p>
<ul>
<li><code>Active: active (running)</code> — daemon is up ✅</li>
<li><code>enabled</code> in the Loaded line — will start on next boot ✅</li>
</ul>
<p>If you see <code>failed</code> or <code>inactive</code>, jump to <a href="https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#troubleshooting">Troubleshooting</a> below.</p>
<hr>
<h3>Step 7 — Confirm the daemon is polling the ESP32</h3>
<p>Watch the live log output for a few seconds:</p>
<pre><code class="language-bash">sudo journalctl -u enclosure-daemon -f
</code></pre>
<p>You should see <code>[poll] reply:</code> lines arriving every 2 seconds:</p>
<pre><code>[daemon] Waiting for ESP32...
[serial] Opened /dev/ttyUSB0
[daemon] ESP responded: @1 OK PONG
Enclosure daemon running on port 8070...
[poll] reply: @2 OK TEMP 24.60 RPM 0 HEATER 0.0 EXHAUST 0.0 ...
[poll] reply: @3 OK TEMP 24.61 RPM 0 HEATER 0.0 EXHAUST 0.0 ...
</code></pre>
<p>Press <code>Ctrl+C</code> to exit the log view.</p>
<hr>
<h3>Step 8 — Final API check</h3>
<p>Confirm the HTTP API is working end-to-end:</p>
<pre><code class="language-bash"># Status (uses cached poller data — no serial I/O)
curl -s http://127.0.0.1:8070/status ; echo

# Ping (hits the ESP32 live)
curl -s http://127.0.0.1:8070/ping ; echo

# Change mode to MANUAL
curl -s -X POST http://127.0.0.1:8070/mode \
  -H "Content-Type: application/json" \
  -d '{"mode":"MANUAL"}' ; echo

# Set heater to 30%
curl -s -X POST http://127.0.0.1:8070/heater \
  -H "Content-Type: application/json" \
  -d '{"value":30}' ; echo

# Set exhaust to 50%
curl -s -X POST http://127.0.0.1:8070/exhaust \
  -H "Content-Type: application/json" \
  -d '{"value":50}' ; echo

# Set target temperature (only active in AUTO mode)
curl -s -X POST http://127.0.0.1:8070/setpoint \
  -H "Content-Type: application/json" \
  -d '{"c":35}' ; echo
</code></pre>
<p>All of these should return JSON with <code>"ok": true</code>.</p>
<hr>
<h2>HTTP API Reference</h2>
<p>All endpoints are on <code>127.0.0.1:8070</code> — localhost only, not accessible from the network directly.</p>

Method | Endpoint | Body | Description
-- | -- | -- | --
GET | /ping | — | Sends PING to ESP32 live, returns PONG reply
GET | /status | — | Returns cached status snapshot (updated every 2s by poller)
POST | /setpoint | {"c": 35.0} | Sets PID target temperature in °C (range: 10–50)
POST | /mode | {"mode": "AUTO"} | Sets control mode: OFF, AUTO, or MANUAL
POST | /heater | {"value": 30.0} | Sets heater duty 0–100%. MANUAL mode only.
POST | /exhaust | {"value": 80.0} | Sets exhaust fan duty 0–100%. MANUAL mode only.


<h3>Status shows <code>ok: false</code></h3>
<p>The daemon is running but lost contact with the ESP32. Check the live log:</p>
<pre><code class="language-bash">sudo journalctl -u enclosure-daemon -f
</code></pre>
<p>You'll see one of:</p>
<ul>
<li><code>[serial] Write error ... closing port</code> — USB connection dropped. Try unplugging and replugging the ESP32. The daemon reconnects automatically.</li>
<li><code>[poll] No reply</code> — ESP32 is connected but not responding. May have crashed or be mid-reboot. Wait a few seconds — it will recover.</li>
</ul>
<h3><code>/dev/ttyUSB0</code> doesn't exist</h3>
<pre><code class="language-bash">ls /dev/ttyUSB* /dev/ttyACM*
</code></pre>
<p>If nothing appears, the Pi isn't detecting the ESP32 at all:</p>
<ul>
<li>Try a different USB cable (data cable, not charge-only)</li>
<li>Try a different USB port on the Pi</li>
<li>Check <code>dmesg | tail -n 20</code> for USB device detection messages</li>
</ul>
<h3>Daemon starts but polls show <code>None</code></h3>
<pre><code>[poll] reply: None
[poll] reply: None
</code></pre>
<p>The ESP32 is connected but not responding to <code>GET STATUS</code>. Possible causes:</p>
<ul>
<li>Firmware hasn't finished booting yet — wait 5–10 seconds</li>
<li>Wrong baud rate — confirm <code>BAUD = 115200</code> in the daemon matches the firmware's <code>Serial.begin(115200)</code></li>
<li>ESP32 is in a fault state — connect to it directly via the Arduino Serial Monitor and send <code>PING</code> manually to check</li>
</ul>
<h3>Pi user can't access <code>/dev/ttyUSB0</code></h3>
<pre><code class="language-bash"># Check group membership
groups pi

# Add pi to dialout group if missing
sudo usermod -aG dialout pi

# Reboot for the group change to take effect
sudo reboot
</code></pre></body></html># Pi Daemon Setup

The Pi daemon (`enclosure_daemon.py`) is a Flask HTTP server that runs permanently in the background on the Raspberry Pi. It owns the USB serial connection to the ESP32 exclusively, and exposes a local HTTP API on port 8070 that the [[OctoPrint plugin](https://claude.ai/chat/OctoPrint-Plugin-Setup)](OctoPrint-Plugin-Setup) talks to.

> **Prerequisites**
> - Raspberry Pi running OctoPi with SSH enabled
> - ESP32 flashed with the HotBox firmware and connected via USB
> - The repo cloned on your development machine

---

## How It Works

The daemon is the middleman between OctoPrint and the ESP32. Nothing else talks to the serial port directly.

```
OctoPrint Plugin
   │  HTTP  →  127.0.0.1:8070
   ▼
Pi Daemon  (enclosure_daemon.py)
   │  USB Serial  →  /dev/ttyUSB0  @  115200 baud
   ▼
ESP32
```

### Startup sequence
1. `connect_serial()` opens `/dev/ttyUSB0` and sends `PING` commands until the ESP32 responds. Retries indefinitely — this handles the Pi booting faster than the ESP32 initialises.
2. A background thread starts running `poller()`, which sends `GET STATUS` to the ESP32 every 2 seconds and caches the result.
3. The Flask HTTP server starts on `127.0.0.1:8070` and begins accepting requests.

### Why a background poller?
Rather than hitting the serial port on every HTTP request (slow, and risks contention), the poller keeps a fresh `_last_status` snapshot in memory. When the OctoPrint plugin calls `GET /status`, the cached value is returned instantly — no serial I/O required.

### Serial locking
A `threading.Lock()` wraps every serial read/write. This prevents the background poller and an incoming HTTP request from both trying to write to the serial port simultaneously, which would corrupt the data stream.

### Reconnection handling
If the serial port drops (ESP32 reset, USB cable glitch), the daemon:
1. Detects the failure on the next write or read attempt
2. Forcefully closes and discards the broken port handle
3. Backs off for 3 seconds before retrying
4. Reopens `/dev/ttyUSB0` automatically on the next command

No reboot required — the daemon is self-healing.

---

## Installation

### Step 1 — SSH into the Pi

Run this on your computer:

```bash
ssh pi@octopi.local
```

Enter the Pi's password when prompted (default: `raspberry` unless changed).

---

### Step 2 — Create the daemon directory and virtual environment

On the Pi, create a dedicated folder and an isolated Python environment for the daemon:

```bash
mkdir -p ~/enclosure_daemon
python3 -m venv ~/enclosure_daemon/venv
```

**Why a virtual environment?**
OctoPi manages its own Python environment separately. Installing packages into the system Python risks breaking OctoPrint. A venv keeps the daemon's dependencies (`flask`, `pyserial`) fully isolated.

---

### Step 3 — Install dependencies

Activate the venv and install the required packages:

```bash
source ~/enclosure_daemon/venv/bin/activate
pip install --upgrade pip
pip install flask pyserial
deactivate
```

Verify the packages installed correctly:

```bash
~/enclosure_daemon/venv/bin/pip list | grep -E "Flask|pyserial"
```

Expected output:

```
Flask       3.x.x
pyserial    3.x.x
```

---

### Step 4 — Copy the daemon script to the Pi

**Option A — Recommended: copy from your computer via `scp`**

Run this on your computer (not inside SSH):

```bash
scp daemon/enclosure_daemon.py pi@octopi.local:/home/pi/enclosure_daemon/
```

**Option B — Edit directly on the Pi**

If you don't have the repo on your computer, SSH in and create the file manually:

```bash
nano ~/enclosure_daemon/enclosure_daemon.py
```

In nano:
- Paste the daemon code
- `Ctrl+O` then `Enter` to save
- `Ctrl+X` to exit

---

### Step 5 — Verify the file is in place

```bash
ls -lh ~/enclosure_daemon/
```

Expected output:

```
drwxr-xr-x  enclosure_daemon/
├── enclosure_daemon.py
└── venv/
```

---

### Step 6 — Test-run the daemon manually

Before setting it up as a service, do a quick sanity check by running it directly. Make sure the ESP32 is plugged into the Pi via USB first.

```bash
source ~/enclosure_daemon/venv/bin/activate
python3 ~/enclosure_daemon/enclosure_daemon.py
```

You should see:

```
[daemon] Waiting for ESP32...
[serial] Opened /dev/ttyUSB0
[daemon] Connected to /dev/ttyUSB0 at 115200
[daemon] ESP responded: @1 OK PONG
Enclosure daemon running on port 8070...
 * Running on http://127.0.0.1:8070
[poll] reply: @2 OK TEMP 24.60 RPM 0 HEATER 0.0 ...
```

With the daemon still running, open a second SSH session and test the HTTP API:

```bash
curl -s http://127.0.0.1:8070/status ; echo
```

Expected response:

```json
{
  "ok": true,
  "parsed": {
    "TEMP": "24.60",
    "RPM": "0",
    "HEATER": "0.0",
    "EXHAUST": "0.0",
    "SETPOINT": "25.0",
    "MODE": "OFF",
    "CONTROL": "0",
    "SAFETY": "0"
  },
  "raw": "@2 OK TEMP 24.60 RPM 0 ...",
  "ts": 1771245866.52,
  "error": ""
}
```

If this works, press `Ctrl+C` to stop the manual run and proceed to the systemd setup below.

**If `/dev/ttyUSB0` not found:**
```bash
ls /dev/ttyUSB*
```
If nothing shows, the ESP32 isn't being detected. Try a different USB cable or port, or check that the CP210x/CH340 driver is available on the Pi.

---

## Systemd Service Setup

Running the daemon manually only lasts until you close the SSH session. The systemd service makes it run permanently in the background and restart automatically if it ever crashes.

---

### Step 1 — Copy the service file to the Pi

From your computer (not inside SSH):

```bash
scp systemd/enclosure-daemon.service pi@octopi.local:/tmp/
```

---

### Step 2 — Move the service file into systemd

SSH into the Pi if you aren't already connected:

```bash
ssh pi@octopi.local
```

Move the file into the systemd directory (requires sudo):

```bash
sudo mv /tmp/enclosure-daemon.service /etc/systemd/system/
```

Verify it landed correctly:

```bash
cat /etc/systemd/system/enclosure-daemon.service
```

You should see the full service file contents with the `[Unit]`, `[Service]`, and `[Install]` sections.

---

### Step 3 — Reload systemd

After adding any new service file, systemd must be told to re-read its configuration:

```bash
sudo systemctl daemon-reload
```

> Always run this after creating or editing a `.service` file — without it, systemd uses the old (or non-existent) version.

---

### Step 4 — Enable the service

Enable the daemon so it starts automatically on every boot:

```bash
sudo systemctl enable enclosure-daemon
```

Expected output:

```
Created symlink /etc/systemd/system/multi-user.target.wants/enclosure-daemon.service
  → /etc/systemd/system/enclosure-daemon.service.
```

---

### Step 5 — Start the daemon now

Enable only registers it for future boots. Start it immediately with:

```bash
sudo systemctl start enclosure-daemon
```

---

### Step 6 — Verify the service is running

```bash
sudo systemctl status enclosure-daemon --no-pager
```

You should see:

```
● enclosure-daemon.service - ESP32 Enclosure Daemon
     Loaded: loaded (/etc/systemd/system/enclosure-daemon.service; enabled)
     Active: active (running) since ...
   Main PID: XXXX (python)
```

The key lines to check:
- `Active: active (running)` — daemon is up ✅
- `enabled` in the Loaded line — will start on next boot ✅

If you see `failed` or `inactive`, jump to [[Troubleshooting](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#troubleshooting)](#troubleshooting) below.

---

### Step 7 — Confirm the daemon is polling the ESP32

Watch the live log output for a few seconds:

```bash
sudo journalctl -u enclosure-daemon -f
```

You should see `[poll] reply:` lines arriving every 2 seconds:

```
[daemon] Waiting for ESP32...
[serial] Opened /dev/ttyUSB0
[daemon] ESP responded: @1 OK PONG
Enclosure daemon running on port 8070...
[poll] reply: @2 OK TEMP 24.60 RPM 0 HEATER 0.0 EXHAUST 0.0 ...
[poll] reply: @3 OK TEMP 24.61 RPM 0 HEATER 0.0 EXHAUST 0.0 ...
```

Press `Ctrl+C` to exit the log view.

---

### Step 8 — Final API check

Confirm the HTTP API is working end-to-end:

```bash
# Status (uses cached poller data — no serial I/O)
curl -s http://127.0.0.1:8070/status ; echo

# Ping (hits the ESP32 live)
curl -s http://127.0.0.1:8070/ping ; echo

# Change mode to MANUAL
curl -s -X POST http://127.0.0.1:8070/mode \
  -H "Content-Type: application/json" \
  -d '{"mode":"MANUAL"}' ; echo

# Set heater to 30%
curl -s -X POST http://127.0.0.1:8070/heater \
  -H "Content-Type: application/json" \
  -d '{"value":30}' ; echo

# Set exhaust to 50%
curl -s -X POST http://127.0.0.1:8070/exhaust \
  -H "Content-Type: application/json" \
  -d '{"value":50}' ; echo

# Set target temperature (only active in AUTO mode)
curl -s -X POST http://127.0.0.1:8070/setpoint \
  -H "Content-Type: application/json" \
  -d '{"c":35}' ; echo
```

All of these should return JSON with `"ok": true`.

---

## HTTP API Reference

All endpoints are on `127.0.0.1:8070` — localhost only, not accessible from the network directly.

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| `GET` | `/ping` | — | Sends `PING` to ESP32 live, returns `PONG` reply |
| `GET` | `/status` | — | Returns cached status snapshot (updated every 2s by poller) |
| `POST` | `/setpoint` | `{"c": 35.0}` | Sets PID target temperature in °C (range: 10–50) |
| `POST` | `/mode` | `{"mode": "AUTO"}` | Sets control mode: `OFF`, `AUTO`, or `MANUAL` |
| `POST` | `/heater` | `{"value": 30.0}` | Sets heater duty 0–100%. MANUAL mode only. |
| `POST` | `/exhaust` | `{"value": 80.0}` | Sets exhaust fan duty 0–100%. MANUAL mode only. |

**Status response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `ok` | bool | `true` if the last ESP32 poll succeeded |
| `parsed.TEMP` | string | Temperature in °C |
| `parsed.RPM` | string | Exhaust fan RPM (0 when fan is off) |
| `parsed.HEATER` | string | Heater duty cycle 0–100 |
| `parsed.EXHAUST` | string | Exhaust fan duty cycle 0–100 |
| `parsed.SETPOINT` | string | Current PID target temperature |
| `parsed.MODE` | string | Current mode: `OFF`, `AUTO`, or `MANUAL` |
| `parsed.CONTROL` | string | `1` if PID is active, `0` if not |
| `parsed.SAFETY` | string | `1` if a safety fault is active, `0` if clear |
| `error` | string | Error message if `ok` is false, empty string otherwise |
| `ts` | float | Unix timestamp of the last successful ESP32 reply |

---

## Service Management Reference

```bash
# Check status
sudo systemctl status enclosure-daemon --no-pager

# Start / stop / restart
sudo systemctl start enclosure-daemon
sudo systemctl stop enclosure-daemon
sudo systemctl restart enclosure-daemon

# Enable / disable auto-start on boot
sudo systemctl enable enclosure-daemon
sudo systemctl disable enclosure-daemon

# Live log feed
sudo journalctl -u enclosure-daemon -f

# Last 100 log lines
sudo journalctl -u enclosure-daemon -n 100 --no-pager

# After editing the service file, always reload before restarting
sudo systemctl daemon-reload
sudo systemctl restart enclosure-daemon
```

---

## Updating the Daemon

After making changes to `enclosure_daemon.py` on your dev machine:

```bash
# Copy the updated file to the Pi
scp daemon/enclosure_daemon.py pi@octopi.local:/home/pi/enclosure_daemon/

# Restart the service to apply changes
ssh pi@octopi.local "sudo systemctl restart enclosure-daemon"

# Confirm it came back up cleanly
ssh pi@octopi.local "sudo journalctl -u enclosure-daemon -n 20 --no-pager"
```

---

## Troubleshooting

### Service shows `failed` or won't start

```bash
sudo journalctl -u enclosure-daemon -n 50 --no-pager
```

Common causes:

| Symptom in log | Cause | Fix |
|----------------|-------|-----|
| `No such file or directory: enclosure_daemon.py` | Wrong path in service file or script wasn't copied | Verify with `ls ~/enclosure_daemon/` |
| `No module named flask` or `No module named serial` | Packages not installed in the venv, or wrong Python path in service file | Re-run `pip install flask pyserial` inside the activated venv |
| `Permission denied: /dev/ttyUSB0` | Pi user not in `dialout` group | Run `sudo usermod -aG dialout pi` then reboot |
| `[Errno 2] No such file or directory: '/dev/ttyUSB0'` | ESP32 not connected or not detected | Check USB cable and connection |

### Status shows `ok: false`

The daemon is running but lost contact with the ESP32. Check the live log:

```bash
sudo journalctl -u enclosure-daemon -f
```

You'll see one of:
- `[serial] Write error ... closing port` — USB connection dropped. Try unplugging and replugging the ESP32. The daemon reconnects automatically.
- `[poll] No reply` — ESP32 is connected but not responding. May have crashed or be mid-reboot. Wait a few seconds — it will recover.

### `/dev/ttyUSB0` doesn't exist

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

If nothing appears, the Pi isn't detecting the ESP32 at all:
- Try a different USB cable (data cable, not charge-only)
- Try a different USB port on the Pi
- Check `dmesg | tail -n 20` for USB device detection messages

### Daemon starts but polls show `None`

```
[poll] reply: None
[poll] reply: None
```

The ESP32 is connected but not responding to `GET STATUS`. Possible causes:
- Firmware hasn't finished booting yet — wait 5–10 seconds
- Wrong baud rate — confirm `BAUD = 115200` in the daemon matches the firmware's `Serial.begin(115200)`
- ESP32 is in a fault state — connect to it directly via the Arduino Serial Monitor and send `PING` manually to check

### Pi user can't access `/dev/ttyUSB0`

```bash
# Check group membership
groups pi

# Add pi to dialout group if missing
sudo usermod -aG dialout pi

# Reboot for the group change to take effect
sudo reboot
```