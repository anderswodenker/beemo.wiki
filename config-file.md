[DEFAULT]
please use international standard (database names): https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
timezone = Europe/Berlin

device_name is also the device id! No spaces or special charakters allowed!
device_name = dev_device

device location for further purpose? just like Names or GPS Data
device_location = Basement

seconds of every cycle to gather data
app_wait_seconds = 900

not implemented yet
errors_before_restart = 3

median for all dataset data (excluding aht and fft)
median = 5

option to delete all data from SD after transfer the data to USB device
delete_after_usb = 0

[AUDIO]
how long the microphone record
duration = 180

sample rate
fs = 8000

True (or 1): the microphone samples .wav files (0.061mb per Second)
wav=0

true: the microphone samples fft data
fft=1

[SCALE]
ratio = 29.805333333333333
offset = 8512671.5
calibrated = 1

weight in grams to calibrate with
calibrate_weight = 7500

turn on sensors
[SENSORS]
scale=0
dht22=0
ds18b20=0
microphone=0
aht20=0