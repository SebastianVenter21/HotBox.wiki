# Pi Daemon Initialisation Steps
---
## 1. SSH into the Raspberry Pi (run this on your computer):
```bash
ssh pi@octopi.local
# then enter Pi's password
```

## 2. On the Pi: create the daemon directory + virtual environment + install deps:
```bash
mkdir -p ~/enclosure_daemon
python3 -m venv ~/enclosure_daemon/venv
source ~/enclosure_daemon/venv/bin/activate
pip install --upgrade pip
pip install flask pyserial
deactivate
```

## 3. Install required Python packages:

```bash
pip install --upgrade pip
pip install flask pyserial
```

## 4. Add Daemon Script

### Option A (recommended): Copy from your computer using scp:
Run this on your computer (NOT inside SSH):

```bash
scp daemon/enclosure_daemon.py pi@octopi.local:/home/pi/enclosure_daemon/
```

### Option B: Edit directly on the Pi (Inside SSH):

```bash
nano ~/enclosure_daemon/enclosure_daemon.py
```

In nano:
   - paste your daemon code
   - Ctrl+O, Enter to save
   - Ctrl+X to exit

## 5. Test-run the daemon manually (optional check):

```bash
source ~/enclosure_daemon/venv/bin/activate
python3 ~/enclosure_daemon/enclosure_daemon.py
```
---

# Systemd Service Setup (Daemon Auto-Start on Boot)

To ensure the enclosure daemon runs automatically in the background (and restarts if it ever crashes), we install it as a **systemd service**.

---

## 1. Copy the Service File to the Pi

From your computer (not inside SSH), copy the provided service file:

```bash
scp systemd/enclosure-daemon.service pi@octopi.local:/tmp/
```

## 2. Move the Service File Into systemd
- SSH into the Pi if you are not already connected:
```bash
ssh pi@octopi.local
```

- Then move the service file into the systemd directory:
```bash
sudo mv /tmp/enclosure-daemon.service /etc/systemd/system/
```

## 3. Reload systemd:
After adding a new service file, reload systemd:

```bash
sudo systemctl daemon-reload
```

## 4. Enable the Service on Boot
Enable the daemon so it starts automatically whenever the Pi boots:

```bash
sudo systemctl enable enclosure-daemon
```

## 5. Start the Daemon Now
Start the service immediately:

```bash
sudo systemctl start enclosure-daemon
```

## 6. Verify the Service is Running
- Check the current status:

```bash
sudo systemctl status enclosure-daemon --no-pager
```

You should see the service marked as:

- active (running)

## 7. View Live Logs (Debugging)
To monitor the daemon output in real time:

```bash
sudo journalctl -u enclosure-daemon -f
```

- Press Ctrl + C to exit the log view.
