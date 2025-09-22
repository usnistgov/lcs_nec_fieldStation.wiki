This wiki highlights how to run the system in the most generic function - onboard logging of data in .txt files. 

## Software Overview
System software is designed to poll sensors every 3 seconds and store measurements in [Redis](https://redis.io/). From there, measurements are averaged every 1-minute (or more depending on settings) and logged onboard the SD card in the ```stn_logs``` directory. Measurements may be sent out using MQTT as JSON packets (using Mosquitto MQTT or AWS IoT Core), which is not documented in this wiki.

Scripts for each sensor live in a respective directory title after the sensor name. Two types of scripts exist, the ```read_x.py``` script which will query the sensor once, and the ```r_poll_x.sh```, which repeatedly runs the sensor polling script. Note that these scripts use **environment variables** to streamline configuration/append system metadata to measurements.


## System Installation

| Step | Description | Command | 
| ---- | ----------- | ------- |
| 1 | Install necessary packages | ```apt install mosquitto mosquitto-clients sysstat redis python3-pil python3-pip git screen i2c-tools jq screen``` |
| 2 | Create system environment variable file (used for sensor location, id, etc.) | 1. Download [environment variables](https://github.com/user-attachments/files/22469054/environment_variables.txt) file. 2. Run ```nano /etc/environment``` and fill in appropriate variables |
| 3 | Install initial python packages | ```pip3 install setuptools adafruit-python-shell redis numpy dotenv``` |
| 4 | Install Adafruit Blinka | ```wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py```<br> ```python3 raspi-blinka.py ```|
| 5 | Install Adafruit Sensor Python Packages | ```pip3 install adafruit-circuitpython-bme280 adafruit-circuitpython-TMP117 adafruit-circuitpython-ssd1306 adafruit-circuitpython-emc2101 adafruit-circuitpython-ads1x15 smbus2```
| 6 | Configure cronjobs | 1. Download [cronjobs](https://github.com/user-attachments/files/22469015/cronjobs.txt) file. 2. Run ```crontab -e``` and enter file in. |

### Environment Variable Help

| Environment Variable | Description |
| -------------------- | ----------- |
| stn_name | Station serial #, used to identify systems as they rotate throughout the network |
| stn_owner | Organization operating the station | 
| stn_loc | Physical deployment location of the stations |
| x_sname | Redis stream name used for sensor querying |
| x_id | Individual sensor serial number, used for real-time calibration processes |
| x_loc | Sensor location in system |
| x_addr | Sensor i2c address (when applicable) |
| tank_conc | Measure tank concentration, used for calibration metadata |
| tank_num_x | Tank serial number, used for calibration metadata |
| active_sensor_cal | K96 used for onboard calibrations, used to control solenoid valve |
| cal_time | System calibration time (in seconds) |
