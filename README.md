# omarchy-lenovo-mouse-fix-guide

Fix for a Lenovo I2C touchpad/mouse not working on boot in Omarchy (Arch Linux). It removes and rescans the I2C PCI device on startup so the touchpad initializes properly.

## Step 1: Create the fix script

Create `/usr/local/bin/fix-touchpad`:

```bash
sudo tee /usr/local/bin/fix-touchpad > /dev/null <<'EOF'
#!/bin/bash

EVENT_PATH="/dev/input/by-path/pci-0000:00:15.0-platform-i2c_designware.0-event-mouse"

if [ -L "$EVENT_PATH" ]; then
    exit 0
fi

echo 1 > /sys/bus/pci/devices/0000:00:15.0/remove
sleep 1
echo 1 > /sys/bus/pci/rescan
EOF
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/fix-touchpad
```

## Step 2: Create the systemd service

Create `/etc/systemd/system/fix-touchpad.service`:

```bash
sudo tee /etc/systemd/system/fix-touchpad.service > /dev/null <<'EOF'
[Unit]
Description=Fix Lenovo I2C touchpad
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/fix-touchpad
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

## Step 3: Enable and run it

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now fix-touchpad.service
```

Check that it ran cleanly:

```bash
systemctl status fix-touchpad.service
```

## Note (if your PCI address is different)

If `0000:00:15.0` does not match your laptop, check the symlink name once the touchpad is working:

```bash
ls -l /dev/input/by-path/ | grep mouse
```

Replace `0000:00:15.0` in `/usr/local/bin/fix-touchpad` with your PCI address.
