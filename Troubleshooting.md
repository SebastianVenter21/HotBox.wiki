<html><head></head><body><h1>Troubleshooting</h1>
<p>This page covers the most common issues across all three layers of the HotBox system. Work through the <strong>Quick Diagnosis</strong> section first to identify which layer the problem is in, then jump to the relevant section.</p>
<hr>
<h2>Quick Diagnosis</h2>
<p>Run these three checks in order. The first one that fails tells you where the problem is.</p>
<h3>Check 1 — Is the ESP32 reachable directly?</h3>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/ping ; echo
</code></pre>

Result | What it means
-- | --
{"ok": true, "reply": "@N OK PONG"} | ESP32 and daemon are healthy. Problem is in the plugin or browser. → OctoPrint Plugin Issues
{"ok": false, "reply": null} | Daemon is running but ESP32 isn't responding. → Daemon / Serial Issues
curl: (7) Failed to connect | Daemon isn't running at all. → Daemon / Serial Issues


<hr>
<h3>Daemon starts but status shows <code>ok: false</code></h3>
<p>The daemon is running but has lost contact with the ESP32. Watch the live log:</p>
<pre><code class="language-bash">sudo journalctl -u enclosure-daemon -f
</code></pre>
<p><strong><code>[serial] Write error ... closing port</code></strong>
The USB connection dropped mid-session. The daemon will close the port and attempt to reopen it automatically. Try unplugging and replugging the ESP32 USB cable — no reboot needed.</p>
<p><strong><code>[poll] No reply — waiting 3s before retry</code></strong>
The ESP32 is connected but not responding. Usually means it's mid-reboot or in a fault state. Wait 5–10 seconds and watch whether it recovers on its own.</p>
<p><strong><code>[poll] reply: None</code> repeatedly</strong>
Serial connection is open but the ESP32 isn't replying to <code>GET STATUS</code>. Check:</p>
<pre><code class="language-bash"># Confirm the port exists
ls /dev/ttyUSB*

# Check if something else has grabbed the port
lsof /dev/ttyUSB0
</code></pre>
<p>If OctoPrint has claimed the port (it will if a printer is connected on the same port), you'll need to assign a different USB port to the ESP32 or configure OctoPrint to ignore it.</p>
<hr>
<h3>ESP32 not detected — no <code>/dev/ttyUSB0</code></h3>
<pre><code class="language-bash">ls /dev/ttyUSB* /dev/ttyACM*
</code></pre>
<p>If nothing appears:</p>
<pre><code class="language-bash"># Check if the OS saw it at all
dmesg | tail -n 20
</code></pre>
<p>Look for lines mentioning <code>cp210x</code>, <code>ch340</code>, or <code>usb</code>. If nothing shows up:</p>
<ul>
<li>Try a different USB cable — many cables are charge-only with no data lines</li>
<li>Try a different USB port on the Pi</li>
<li>Try the ESP32 on your development machine to confirm it's not a hardware fault</li>
</ul>
<hr>
<h3>Daemon loses connection after running for a while</h3>
<p>This was a known bug in earlier versions of the daemon where a stale serial handle would never recover without a reboot. The fixed daemon handles this by:</p>
<ol>
<li>Detecting write/read failures and forcefully closing the port</li>
<li>Automatically reopening on the next command</li>
<li>Backing off 3 seconds between retries</li>
</ol>
<p>If you're still seeing this, confirm you're running the latest daemon version:</p>
<pre><code class="language-bash">head -n 5 ~/enclosure_daemon/enclosure_daemon.py
grep "RECONNECT_DELAY" ~/enclosure_daemon/enclosure_daemon.py
</code></pre>
<p><code>RECONNECT_DELAY</code> should be present. If it's missing, you're running the old version — redeploy from the repo.</p>
<hr>
<h3>Serial port flooding / daemon too slow to respond</h3>
<p>If the daemon log is full of back-to-back requests with no gaps, the OctoPrint plugin JavaScript may have stacked multiple polling intervals. This happens if the page was refreshed multiple times without proper cleanup.</p>
<p>Check the polling interval in the plugin JS:</p>
<pre><code class="language-bash">grep "setInterval" ~/.octoprint/plugins/enclosure_proxy/static/js/enclosure_proxy.js
</code></pre>
<p>Should show <code>3000</code> (3 seconds). If it shows <code>2000</code> or less, you're running an older version of the JS — redeploy from the repo and restart OctoPrint.</p>
<hr>
<h2>OctoPrint Plugin Issues</h2>
<h3>Sidebar panel not visible</h3>
<p>The plugin didn't load. Check:</p>
<pre><code class="language-bash">tail -n 100 ~/.octoprint/logs/octoprint.log | grep -i enclosure
</code></pre>
<p><strong>No output at all</strong> — plugin files are missing:</p>
<pre><code class="language-bash">ls ~/.octoprint/plugins/enclosure_proxy/
</code></pre>
<p>Expected:</p>
<pre><code>__init__.py
templates/
static/
</code></pre>
<p>If the folder is empty or missing, redeploy the plugin files from the repo.</p>
<p><strong>Python traceback</strong> — syntax or import error in <code>__init__.py</code>. Read the traceback to identify the line, fix it, and restart:</p>
<pre><code class="language-bash">sudo systemctl restart octoprint
</code></pre>
<p><strong><code>EnclosureProxyPlugin started</code> is present but no sidebar</strong> — template file is missing:</p>
<pre><code class="language-bash">ls ~/.octoprint/plugins/enclosure_proxy/templates/
</code></pre>
<p>Should contain <code>enclosure_proxy_sidebar.jinja2</code>. If missing, copy it from the repo and restart OctoPrint.</p>
<hr>
<h3>API returns 404</h3>
<pre><code class="language-bash">curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo
</code></pre>
<p>The plugin loaded but its API routes aren't registered. Usually caused by an import error that prevented the class from being defined. Check:</p>
<pre><code class="language-bash">tail -n 50 ~/.octoprint/logs/octoprint.log | grep -i enclosure
</code></pre>
<p>Look for <code>AttributeError</code>, <code>ImportError</code>, or <code>SyntaxError</code>. Fix the issue in <code>__init__.py</code> and restart OctoPrint.</p>
<hr>
<h3>API returns 500</h3>
<p>The plugin is running but crashing when it handles a request. Watch the log while triggering a request:</p>
<pre><code class="language-bash"># Terminal 1 — watch the log
tail -f ~/.octoprint/logs/octoprint.log

# Terminal 2 — trigger a request
curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo
</code></pre>
<p>The traceback will appear in Terminal 1. Most common cause is <code>from flask import jsonify</code> missing at the top of <code>__init__.py</code>.</p>
<hr>
<h3>API returns 502</h3>
<p>The plugin is working but can't reach the daemon on port 8070:</p>
<pre><code class="language-bash"># Check daemon is running
sudo systemctl status enclosure-daemon --no-pager

# Check daemon is listening on 8070
curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p>If the daemon is down, restart it:</p>
<pre><code class="language-bash">sudo systemctl start enclosure-daemon
</code></pre>
<hr>
<h3>Sidebar shows <code>NO SIGNAL</code></h3>
<p>The plugin is working and the daemon is running, but the daemon has lost contact with the ESP32. The daemon's <code>_last_status</code> has <code>ok: false</code>.</p>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p>Check the <code>error</code> field in the response — it will describe what went wrong. Then follow the <a href="https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#daemon--serial-issues">Daemon / Serial Issues</a> steps above.</p>
<hr>
<h3>Mode buttons do nothing</h3>
<p>Click a mode button and watch the browser console (<code>F12 → Console</code>) for errors.</p>
<p><strong><code>401 Unauthorized</code></strong> — API key issue. OctoPrint's global API key is deprecated in newer versions. Generate an application key at <strong>OctoPrint → Settings → Application Keys</strong> and update any curl commands you use for testing. The browser UI uses OctoPrint's session auth automatically and shouldn't hit this.</p>
<p><strong><code>404</code></strong> — Plugin routes not registered. See <a href="https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#api-returns-404">API returns 404</a> above.</p>
<p><strong>No error but ESP32 doesn't change mode</strong> — Check if a safety fault is active:</p>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p>If <code>SAFETY: 1</code>, the ESP32 is rejecting the AUTO command. See <a href="https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#safety-fault-active">Safety Fault Active</a> below.</p>
<hr>
<h3>Sliders jump back after releasing</h3>
<p>The status poll fired immediately after the slider command and overwrote the slider position with the (not-yet-updated) cached value from the daemon.</p>
<p>Check the poller interval in the JS:</p>
<pre><code class="language-bash">grep "setInterval" ~/.octoprint/plugins/enclosure_proxy/static/js/enclosure_proxy.js
</code></pre>
<p>Should be <code>3000</code>. The 3-second interval is intentionally longer than the serial round-trip (~500ms) to avoid this race. If you're still seeing it, the daemon is responding slowly — check serial health with:</p>
<pre><code class="language-bash">sudo journalctl -u enclosure-daemon -f
</code></pre>
<hr>
<h3>Plugin version shows <code>?</code> in OctoPrint logs</h3>
<pre><code>'plugins': 'enclosure_proxy:?'
</code></pre>
<p>This is normal and harmless. The <code>?</code> appears because the plugin isn't installed through the OctoPrint plugin manager — it's a manually placed folder with no <code>setup.py</code> or version metadata. It has no effect on functionality.</p>
<hr>
<h2>Firmware / ESP32 Issues</h2>
<h3>ESP32 not responding to PING</h3>
<p>Connect the ESP32 directly to your <strong>development machine</strong> (not the Pi) and open the Serial Monitor in Arduino IDE or PlatformIO at <strong>115200 baud</strong>. Send:</p>
<pre><code>PING
</code></pre>
<p>Expected response:</p>
<pre><code>OK READY        ← on boot
@0 OK PONG      ← response to PING (no message ID prefix since you didn't send one)
</code></pre>
<p><strong>No response at all</strong> — firmware may not be flashed. Re-upload via PlatformIO:</p>
<pre><code>pio run --target upload
</code></pre>
<p><strong>Garbled output</strong> — wrong baud rate in the Serial Monitor. Make sure it's set to <code>115200</code>.</p>
<p><strong><code>ERR BME280_NOT_FOUND</code></strong> — BME280 sensor not detected on I2C. Check wiring to pins SDA/SCL and confirm the sensor address is <code>0x76</code>. The firmware halts in a <code>while(1)</code> loop after this error — nothing else will work until the sensor is connected.</p>
<hr>
<h3>Temperature reading is wrong or frozen</h3>
<p>Check the raw value from the Serial Monitor:</p>
<pre><code>GET STATUS
</code></pre>
<p><strong>Temperature is always 0.0 or NaN</strong> — BME280 wiring issue. Check I2C connections (SDA, SCL, VCC, GND).</p>
<p><strong>Temperature is reading but seems offset</strong> — BME280 is picking up self-heating from nearby components. Reposition the sensor away from the ESP32, heater, and power circuitry.</p>
<p><strong>Temperature is frozen and never updates</strong> — The <code>loop()</code> may be blocking somewhere. Check the Serial Monitor for any crash output or repeated error messages.</p>
<hr>
<h3>RPM shows 10000 at idle</h3>
<p>Boot-noise artifact. At startup, electrical noise on the tachometer pin (GPIO 35) produces a spurious valid RPM reading which gets stored as <code>lastValidRPM</code>. Every subsequent NaN reading (fan is off, no pulses) falls back to that bogus value.</p>
<p><strong>Fix:</strong> The corrected firmware uses <code>exhaustDuty</code> to gate the fallback:</p>
<pre><code class="language-cpp">currentRPM = (exhaustDuty &gt; 0.0) ? lastValidRPM : 0.0;
</code></pre>
<p>If you're seeing 10000 at idle, you're running the old firmware. Reflash from the repo:</p>
<pre><code>pio run --target upload
</code></pre>
<hr>
<h3>Can't enter AUTO mode — command silently rejected</h3>
<p>Check if a safety fault is active:</p>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p>If <code>"SAFETY": "1"</code>, the ESP32 exceeded <code>MAX_TEMP_C</code> (60°C) at some point and locked out AUTO mode as a failsafe.</p>
<p><strong>To recover:</strong></p>
<ol>
<li>Identify and resolve the root cause of the overtemperature condition</li>
<li>Send the fault reset command:</li>
</ol>
<pre><code class="language-bash">curl -s -X POST http://127.0.0.1:8070/mode \
  -H "Content-Type: application/json" \
  -d '{"mode":"RESET_FAULT"}' ; echo
</code></pre>
<p>Expected response: <code>{"ok": true, "reply": "@N OK FAULT_CLEARED"}</code></p>
<ol start="3">
<li>Confirm <code>SAFETY</code> is now <code>0</code>:</li>
</ol>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<ol start="4">
<li>AUTO mode can now be re-enabled.</li>
</ol>
<hr>
<h3>Safety fault Active</h3>
<pre><code>"SAFETY": "1"
"MODE": "OFF"
</code></pre>
<p>The enclosure exceeded 60°C. The firmware has:</p>
<ul>
<li>Shut off the heater</li>
<li>Forced the exhaust fan to 100%</li>
<li>Blocked AUTO mode</li>
</ul>
<p>Do <strong>not</strong> reset the fault until the actual hardware issue is identified. Common causes:</p>
<ul>
<li>Heater duty was set too high in MANUAL mode</li>
<li>PID setpoint was set too high (above 50°C shouldn't be possible — setpoint is clamped — but check anyway)</li>
<li>Ambient temperature plus heater output exceeded the safety limit</li>
<li>BME280 sensor is mounted too close to the heater element and reading artificially high</li>
</ul>
<p>Once the cause is resolved, send <code>RESET_FAULT</code> as described above.</p>
<hr>
<h3>PID overshooting the setpoint badly</h3>
<p>The PID gains are defined at the top of <code>main.cpp</code>:</p>
<pre><code class="language-cpp">#define KP 25.0
#define KI 0.15
#define KD 40.0
</code></pre>
<p><strong>Large overshoot on first heat-up</strong> — increase <code>KD</code> (derivative term acts as a brake). Try <code>KD 60.0</code>.</p>
<p><strong>Oscillating around setpoint</strong> — reduce <code>KP</code> or increase <code>KD</code>.</p>
<p><strong>Never reaches setpoint / very slow</strong> — increase <code>KP</code> or reduce <code>KD</code>.</p>
<p><strong>Steady-state offset (gets close but never hits setpoint)</strong> — increase <code>KI</code> slightly. The integral term corrects for persistent small errors.</p>
<p>After changing gains, reflash the firmware and monitor the response by watching the daemon log:</p>
<pre><code class="language-bash">sudo journalctl -u enclosure-daemon -f
</code></pre>
<p>Watch <code>TEMP</code> values relative to <code>SETPOINT</code> over several minutes.</p>
<hr>
<h3>Heater or exhaust not responding in MANUAL mode</h3>
<p>Confirm the mode was actually set to MANUAL first:</p>
<pre><code class="language-bash">curl -s http://127.0.0.1:8070/status ; echo
</code></pre>
<p><code>"MODE": "MANUAL"</code> must be present. If it shows <code>OFF</code> or <code>AUTO</code>, the mode change didn't reach the ESP32 — check serial connectivity.</p>
<p>The firmware only accepts <code>SET HEATER</code> and <code>SET EXHAUST</code> commands when <code>modeStr == "MANUAL"</code>. In <code>OFF</code> or <code>AUTO</code> mode these commands are silently ignored.</p>
<hr>
<h2>Useful Commands — Quick Reference</h2>
<pre><code class="language-bash"># ── Daemon ────────────────────────────────────────────────────────────────
sudo systemctl status enclosure-daemon --no-pager   # is it running?
sudo systemctl restart enclosure-daemon             # restart after changes
sudo journalctl -u enclosure-daemon -f              # live log
sudo journalctl -u enclosure-daemon -n 50 --no-pager  # last 50 lines

# ── Daemon API (direct) ───────────────────────────────────────────────────
curl -s http://127.0.0.1:8070/status ; echo         # cached status
curl -s http://127.0.0.1:8070/ping ; echo            # live ESP32 ping

# ── OctoPrint plugin API ──────────────────────────────────────────────────
curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo                   # status via plugin

# ── OctoPrint ─────────────────────────────────────────────────────────────
sudo systemctl restart octoprint                    # restart OctoPrint
tail -f ~/.octoprint/logs/octoprint.log             # live OctoPrint log
tail -n 100 ~/.octoprint/logs/octoprint.log | grep -i enclosure  # filter

# ── Serial port ───────────────────────────────────────────────────────────
ls /dev/ttyUSB* /dev/ttyACM*                        # check port exists
lsof /dev/ttyUSB0                                   # check who owns it
dmesg | tail -n 20                                  # USB device detection
groups pi                                           # check dialout membership
</code></pre></body></html># Troubleshooting

This page covers the most common issues across all three layers of the HotBox system. Work through the **Quick Diagnosis** section first to identify which layer the problem is in, then jump to the relevant section.

---

## Quick Diagnosis

Run these three checks in order. The first one that fails tells you where the problem is.

### Check 1 — Is the ESP32 reachable directly?
```bash
curl -s http://127.0.0.1:8070/ping ; echo
```

| Result | What it means |
|--------|---------------|
| `{"ok": true, "reply": "@N OK PONG"}` | ESP32 and daemon are healthy. Problem is in the plugin or browser. → [[OctoPrint Plugin Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#octoprint-plugin-issues)](#octoprint-plugin-issues) |
| `{"ok": false, "reply": null}` | Daemon is running but ESP32 isn't responding. → [[Daemon / Serial Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#daemon--serial-issues)](#daemon--serial-issues) |
| `curl: (7) Failed to connect` | Daemon isn't running at all. → [[Daemon / Serial Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#daemon--serial-issues)](#daemon--serial-issues) |

### Check 2 — Is the daemon service running?
```bash
sudo systemctl status enclosure-daemon --no-pager
```

| Result | What it means |
|--------|---------------|
| `active (running)` | Daemon is up. Problem is serial or ESP32. → [[Daemon / Serial Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#daemon--serial-issues)](#daemon--serial-issues) |
| `failed` or `inactive` | Daemon crashed or never started. Check the log: `sudo journalctl -u enclosure-daemon -n 50 --no-pager` |

### Check 3 — Is the OctoPrint plugin loaded?
```bash
tail -n 100 ~/.octoprint/logs/octoprint.log | grep -i enclosure
```

| Result | What it means |
|--------|---------------|
| `EnclosureProxyPlugin started` | Plugin loaded fine. Problem is API or frontend. → [[OctoPrint Plugin Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#octoprint-plugin-issues)](#octoprint-plugin-issues) |
| Python traceback | Plugin failed to load. → [[OctoPrint Plugin Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#octoprint-plugin-issues)](#octoprint-plugin-issues) |
| No output at all | Plugin files are missing or in the wrong location. → [[OctoPrint Plugin Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#octoprint-plugin-issues)](#octoprint-plugin-issues) |

---

## Daemon / Serial Issues

### Daemon won't start

Check the service log for the exact error:
```bash
sudo journalctl -u enclosure-daemon -n 50 --no-pager
```

| Error in log | Cause | Fix |
|--------------|-------|-----|
| `No such file or directory: enclosure_daemon.py` | Script not copied to the Pi or wrong path in service file | Run `ls ~/enclosure_daemon/` to verify the file exists |
| `No module named flask` or `No module named serial` | Packages not installed in the venv, or service file points to wrong Python | Activate the venv and reinstall: `source ~/enclosure_daemon/venv/bin/activate && pip install flask pyserial` |
| `Permission denied: /dev/ttyUSB0` | Pi user not in the `dialout` group | `sudo usermod -aG dialout pi` then reboot |
| `[Errno 2] No such file or directory: '/dev/ttyUSB0'` | [ESP32 not detected](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#esp32-not-detected-no-devttyusb0) | See [ESP32 not detected](#esp32-not-detected-no-devttyusb0) below |

---

### Daemon starts but status shows `ok: false`

The daemon is running but has lost contact with the ESP32. Watch the live log:
```bash
sudo journalctl -u enclosure-daemon -f
```

**`[serial] Write error ... closing port`**
The USB connection dropped mid-session. The daemon will close the port and attempt to reopen it automatically. Try unplugging and replugging the ESP32 USB cable — no reboot needed.

**`[poll] No reply — waiting 3s before retry`**
The ESP32 is connected but not responding. Usually means it's mid-reboot or in a fault state. Wait 5–10 seconds and watch whether it recovers on its own.

**`[poll] reply: None` repeatedly**
Serial connection is open but the ESP32 isn't replying to `GET STATUS`. Check:
```bash
# Confirm the port exists
ls /dev/ttyUSB*

# Check if something else has grabbed the port
lsof /dev/ttyUSB0
```
If OctoPrint has claimed the port (it will if a printer is connected on the same port), you'll need to assign a different USB port to the ESP32 or configure OctoPrint to ignore it.

---

### ESP32 not detected — no `/dev/ttyUSB0`

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

If nothing appears:
```bash
# Check if the OS saw it at all
dmesg | tail -n 20
```

Look for lines mentioning `cp210x`, `ch340`, or `usb`. If nothing shows up:
- Try a different USB cable — many cables are charge-only with no data lines
- Try a different USB port on the Pi
- Try the ESP32 on your development machine to confirm it's not a hardware fault

---

### Daemon loses connection after running for a while

This was a known bug in earlier versions of the daemon where a stale serial handle would never recover without a reboot. The fixed daemon handles this by:
1. Detecting write/read failures and forcefully closing the port
2. Automatically reopening on the next command
3. Backing off 3 seconds between retries

If you're still seeing this, confirm you're running the latest daemon version:
```bash
head -n 5 ~/enclosure_daemon/enclosure_daemon.py
grep "RECONNECT_DELAY" ~/enclosure_daemon/enclosure_daemon.py
```

`RECONNECT_DELAY` should be present. If it's missing, you're running the old version — redeploy from the repo.

---

### Serial port flooding / daemon too slow to respond

If the daemon log is full of back-to-back requests with no gaps, the OctoPrint plugin JavaScript may have stacked multiple polling intervals. This happens if the page was refreshed multiple times without proper cleanup.

Check the polling interval in the plugin JS:
```bash
grep "setInterval" ~/.octoprint/plugins/enclosure_proxy/static/js/enclosure_proxy.js
```

Should show `3000` (3 seconds). If it shows `2000` or less, you're running an older version of the JS — redeploy from the repo and restart OctoPrint.

---

## OctoPrint Plugin Issues

### Sidebar panel not visible

The plugin didn't load. Check:
```bash
tail -n 100 ~/.octoprint/logs/octoprint.log | grep -i enclosure
```

**No output at all** — plugin files are missing:
```bash
ls ~/.octoprint/plugins/enclosure_proxy/
```
Expected:
```
__init__.py
templates/
static/
```
If the folder is empty or missing, redeploy the plugin files from the repo.

**Python traceback** — syntax or import error in `__init__.py`. Read the traceback to identify the line, fix it, and restart:
```bash
sudo systemctl restart octoprint
```

**`EnclosureProxyPlugin started` is present but no sidebar** — template file is missing:
```bash
ls ~/.octoprint/plugins/enclosure_proxy/templates/
```
Should contain `enclosure_proxy_sidebar.jinja2`. If missing, copy it from the repo and restart OctoPrint.

---

### API returns 404

```bash
curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo
```

The plugin loaded but its API routes aren't registered. Usually caused by an import error that prevented the class from being defined. Check:
```bash
tail -n 50 ~/.octoprint/logs/octoprint.log | grep -i enclosure
```
Look for `AttributeError`, `ImportError`, or `SyntaxError`. Fix the issue in `__init__.py` and restart OctoPrint.

---

### API returns 500

The plugin is running but crashing when it handles a request. Watch the log while triggering a request:
```bash
# Terminal 1 — watch the log
tail -f ~/.octoprint/logs/octoprint.log

# Terminal 2 — trigger a request
curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo
```
The traceback will appear in Terminal 1. Most common cause is `from flask import jsonify` missing at the top of `__init__.py`.

---

### API returns 502

The plugin is working but can't reach the daemon on port 8070:
```bash
# Check daemon is running
sudo systemctl status enclosure-daemon --no-pager

# Check daemon is listening on 8070
curl -s http://127.0.0.1:8070/status ; echo
```
If the daemon is down, restart it:
```bash
sudo systemctl start enclosure-daemon
```

---

### Sidebar shows `NO SIGNAL`

The plugin is working and the daemon is running, but the daemon has lost contact with the ESP32. The daemon's `_last_status` has `ok: false`.
```bash
curl -s http://127.0.0.1:8070/status ; echo
```
Check the `error` field in the response — it will describe what went wrong. Then follow the [[Daemon / Serial Issues](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#daemon--serial-issues)](#daemon--serial-issues) steps above.

---

### Mode buttons do nothing

Click a mode button and watch the browser console (`F12 → Console`) for errors.

**`401 Unauthorized`** — API key issue. OctoPrint's global API key is deprecated in newer versions. Generate an application key at **OctoPrint → Settings → Application Keys** and update any curl commands you use for testing. The browser UI uses OctoPrint's session auth automatically and shouldn't hit this.

**`404`** — Plugin routes not registered. See [[API returns 404](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#api-returns-404)](#api-returns-404) above.

**No error but ESP32 doesn't change mode** — Check if a safety fault is active:
```bash
curl -s http://127.0.0.1:8070/status ; echo
```
If `SAFETY: 1`, the ESP32 is rejecting the AUTO command. See [[Safety Fault Active](https://claude.ai/chat/ad23f982-7037-4a77-9e83-c6d59527a6c9#safety-fault-active)](#safety-fault-active) below.

---

### Sliders jump back after releasing

The status poll fired immediately after the slider command and overwrote the slider position with the (not-yet-updated) cached value from the daemon.

Check the poller interval in the JS:
```bash
grep "setInterval" ~/.octoprint/plugins/enclosure_proxy/static/js/enclosure_proxy.js
```

Should be `3000`. The 3-second interval is intentionally longer than the serial round-trip (~500ms) to avoid this race. If you're still seeing it, the daemon is responding slowly — check serial health with:
```bash
sudo journalctl -u enclosure-daemon -f
```

---

### Plugin version shows `?` in OctoPrint logs

```
'plugins': 'enclosure_proxy:?'
```

This is normal and harmless. The `?` appears because the plugin isn't installed through the OctoPrint plugin manager — it's a manually placed folder with no `setup.py` or version metadata. It has no effect on functionality.

---

## Firmware / ESP32 Issues

### ESP32 not responding to PING

Connect the ESP32 directly to your **development machine** (not the Pi) and open the Serial Monitor in Arduino IDE or PlatformIO at **115200 baud**. Send:
```
PING
```
Expected response:
```
OK READY        ← on boot
@0 OK PONG      ← response to PING (no message ID prefix since you didn't send one)
```

**No response at all** — firmware may not be flashed. Re-upload via PlatformIO:
```
pio run --target upload
```

**Garbled output** — wrong baud rate in the Serial Monitor. Make sure it's set to `115200`.

**`ERR BME280_NOT_FOUND`** — BME280 sensor not detected on I2C. Check wiring to pins SDA/SCL and confirm the sensor address is `0x76`. The firmware halts in a `while(1)` loop after this error — nothing else will work until the sensor is connected.

---

### Temperature reading is wrong or frozen

Check the raw value from the Serial Monitor:
```
GET STATUS
```

**Temperature is always 0.0 or NaN** — BME280 wiring issue. Check I2C connections (SDA, SCL, VCC, GND).

**Temperature is reading but seems offset** — BME280 is picking up self-heating from nearby components. Reposition the sensor away from the ESP32, heater, and power circuitry.

**Temperature is frozen and never updates** — The `loop()` may be blocking somewhere. Check the Serial Monitor for any crash output or repeated error messages.

---

### RPM shows 10000 at idle

Boot-noise artifact. At startup, electrical noise on the tachometer pin (GPIO 35) produces a spurious valid RPM reading which gets stored as `lastValidRPM`. Every subsequent NaN reading (fan is off, no pulses) falls back to that bogus value.

**Fix:** The corrected firmware uses `exhaustDuty` to gate the fallback:
```cpp
currentRPM = (exhaustDuty > 0.0) ? lastValidRPM : 0.0;
```
If you're seeing 10000 at idle, you're running the old firmware. Reflash from the repo:
```
pio run --target upload
```

---

### Can't enter AUTO mode — command silently rejected

Check if a safety fault is active:
```bash
curl -s http://127.0.0.1:8070/status ; echo
```

If `"SAFETY": "1"`, the ESP32 exceeded `MAX_TEMP_C` (60°C) at some point and locked out AUTO mode as a failsafe.

**To recover:**
1. Identify and resolve the root cause of the overtemperature condition
2. Send the fault reset command:
```bash
curl -s -X POST http://127.0.0.1:8070/mode \
  -H "Content-Type: application/json" \
  -d '{"mode":"RESET_FAULT"}' ; echo
```
Expected response: `{"ok": true, "reply": "@N OK FAULT_CLEARED"}`

3. Confirm `SAFETY` is now `0`:
```bash
curl -s http://127.0.0.1:8070/status ; echo
```
4. AUTO mode can now be re-enabled.

---

### Safety fault Active

```
"SAFETY": "1"
"MODE": "OFF"
```

The enclosure exceeded 60°C. The firmware has:
- Shut off the heater
- Forced the exhaust fan to 100%
- Blocked AUTO mode

Do **not** reset the fault until the actual hardware issue is identified. Common causes:
- Heater duty was set too high in MANUAL mode
- PID setpoint was set too high (above 50°C shouldn't be possible — setpoint is clamped — but check anyway)
- Ambient temperature plus heater output exceeded the safety limit
- BME280 sensor is mounted too close to the heater element and reading artificially high

Once the cause is resolved, send `RESET_FAULT` as described above.

---

### PID overshooting the setpoint badly

The PID gains are defined at the top of `main.cpp`:

```cpp
#define KP 25.0
#define KI 0.15
#define KD 40.0
```

**Large overshoot on first heat-up** — increase `KD` (derivative term acts as a brake). Try `KD 60.0`.

**Oscillating around setpoint** — reduce `KP` or increase `KD`.

**Never reaches setpoint / very slow** — increase `KP` or reduce `KD`.

**Steady-state offset (gets close but never hits setpoint)** — increase `KI` slightly. The integral term corrects for persistent small errors.

After changing gains, reflash the firmware and monitor the response by watching the daemon log:
```bash
sudo journalctl -u enclosure-daemon -f
```
Watch `TEMP` values relative to `SETPOINT` over several minutes.

---

### Heater or exhaust not responding in MANUAL mode

Confirm the mode was actually set to MANUAL first:
```bash
curl -s http://127.0.0.1:8070/status ; echo
```
`"MODE": "MANUAL"` must be present. If it shows `OFF` or `AUTO`, the mode change didn't reach the ESP32 — check serial connectivity.

The firmware only accepts `SET HEATER` and `SET EXHAUST` commands when `modeStr == "MANUAL"`. In `OFF` or `AUTO` mode these commands are silently ignored.

---

## Useful Commands — Quick Reference

```bash
# ── Daemon ────────────────────────────────────────────────────────────────
sudo systemctl status enclosure-daemon --no-pager   # is it running?
sudo systemctl restart enclosure-daemon             # restart after changes
sudo journalctl -u enclosure-daemon -f              # live log
sudo journalctl -u enclosure-daemon -n 50 --no-pager  # last 50 lines

# ── Daemon API (direct) ───────────────────────────────────────────────────
curl -s http://127.0.0.1:8070/status ; echo         # cached status
curl -s http://127.0.0.1:8070/ping ; echo            # live ESP32 ping

# ── OctoPrint plugin API ──────────────────────────────────────────────────
curl -s http://127.0.0.1/api/plugin/enclosure_proxy \
  -H "X-Api-Key: YOUR_KEY" ; echo                   # status via plugin

# ── OctoPrint ─────────────────────────────────────────────────────────────
sudo systemctl restart octoprint                    # restart OctoPrint
tail -f ~/.octoprint/logs/octoprint.log             # live OctoPrint log
tail -n 100 ~/.octoprint/logs/octoprint.log | grep -i enclosure  # filter

# ── Serial port ───────────────────────────────────────────────────────────
ls /dev/ttyUSB* /dev/ttyACM*                        # check port exists
lsof /dev/ttyUSB0                                   # check who owns it
dmesg | tail -n 20                                  # USB device detection
groups pi                                           # check dialout membership
```