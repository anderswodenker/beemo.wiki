# stick the usb into the device

- LED flashes 3 times: USB Stick is mounted
- LED turns on green: Everything is transferd to the USB Stick. System is rebooting. Unplug the USB.
- LED blinks red: Error. Maybe not enought space on the usb stick, wrong format or system damage


# OPTIONS

## change config over USB
create a folder with the device ID (on the USB device) and put the new config in it (name it conf.ini). The System will automatically regnocnize the new config and replace it. **No reboot needed!**

## update the system
**!!! in development !!!**

create a folder named update on the usb stick (root) and put the new version in it, the system will update to the new version and reboot

DIRECTORY EXAMPLE

-root (stick root)

--update

---app files (including main.py, sensorlib etc..)