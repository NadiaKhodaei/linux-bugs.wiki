# H340 Arduino Not Detected on Linux
🧾 Problem

`CH340-based Arduino doesn't show up as /dev/ttyUSB0.`


dmesg shows:

usbfs: interface 0 claimed by ch341 while 'brltty' sets config #1
ch341-uart converter now disconnected from ttyUSB0

✅ Fix
1. Remove or disable brltty:

`sudo apt purge brltty`
`# or:`
`sudo systemctl stop brltty`
`sudo systemctl disable brltty`

2. Add udev rule:

`sudo nano /etc/udev/rules.d/99-ch340.rules`

Paste:

`SUBSYSTEM=="usb", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", MODE="0666", GROUP="plugdev"`

Then:

`sudo udevadm control --reload-rules`
`sudo udevadm trigger`

3. Reconnect device:

`ls /dev/ttyUSB0`

🧪 Notes

    Use a proper USB data cable.

    Run lsusb to confirm CH340 (should show 1a86:7523).

    Works with Arduino IDE and avrdude.