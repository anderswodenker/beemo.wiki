# OPTIONS
(all files must be in the directory with the name of the hive id)

## change config over USB
-- conf.ini <br>
the config on the system will be overwritten, except of the scale calibration data

## tare the scale
-- tara

## reset scale
-- reset

## wittypi schedule script
-- schedule.wpi


## update the system
**!!! in development !!!**

create a folder named update on the usb stick (root) and put the new version in it, the system will update to the new version and reboot

DIRECTORY EXAMPLE

-root (stick root)

--update

---app files (including main.py, sensorlib etc..)