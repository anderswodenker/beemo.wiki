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

## change WLAN Network
-- wpa_supplicant.conf

`country=DE`
`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`
`update_config=1`
`network={`
        ``ssid="YOURSSID"``
        ``psk="SUPERPASSWORD"``
        ``key_mgmt=WPA-PSK``
`}`


## Update system
-- update

