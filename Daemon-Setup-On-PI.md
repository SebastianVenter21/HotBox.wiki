# Pi Daemon Initialisation Steps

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

### Next, we install the daemon as a systemd service so it runs automatically on boot.