_true = 1_
_false = 0_

# conf.ini

[DEFAULT] <br>
**please use international standard (database names):  https://en.wikipedia.org/wiki/List_of_tz_database_time_zones** <br>
`timezone = Europe/Berlin` <br>

**device_name is also the device id! No spaces or special charakters allowed!** <br>
`device_name = dev_device`   <br>

**device location for further purpose? just like Names or GPS Data** <br>
`device_location = Basement` <br>

**seconds of every cycle to gather data (if no wittypi connected)** <br>
`app_wait_seconds = 900` <br>

**not implemented yet** <br>
`errors_before_restart = 3` <br>

**median for all dataset data (excluding aht and fft)** <br>
`median = 5` <br>

[Online Caluclator](https://techoverflow.net/2020/01/10/fft-frequency-resolution-calculator/) <br>
[AUDIO] <br>
**how long the microphone record** <br>
`duration = 180` <br>

**sample rate** <br>
`fs = 8000` <br>
`nperseg = 4096` <br>
`noverlap = 2048` <br>
`nfft = 4096` <br>

[SCALE] <br>
`ratio = 29.805333333333333` <br>
`offset = 8512671.5` <br>
`calibrated = 1` <br>

**weight in grams to calibrate with** <br>
`calibrate_weight = 7500` <br>

**turn on sensors** <br>
[DATA] <br>
`scale=0` <br>
`dht22=0` <br>
`ds18b20=0` <br>
`fft=0` <br>
**true: the microphone samples .wav files (0.061mb per Second)** <br>
`wav=0` <br>
`aht20=0` <br>


**not implemented yet**
[ERROR]
`connection=0` <br>
`system=0` <br>
`scale=0` <br>
`dht22=0` <br>
`ds18b20=0` <br>
`fft=0` <br>
`wav=0` <br>
`aht20=0` <br>