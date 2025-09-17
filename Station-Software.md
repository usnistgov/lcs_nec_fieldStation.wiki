This wiki highlights how to run the system in the most generic function - onboard logging of data in .txt files. 

## Software Overview
System software is designed to poll sensors every 3 seconds and store measurements in [Redis](https://redis.io/). From there, measurements are averaged every 1-minute (or more depending on settings) and logged onboard the SD card in the ```stn_logs``` directory. Measurements may be sent out using MQTT as JSON packets (using Mosquitto MQTT or AWS IoT Core), which is not documented in this wiki.

Scripts for each sensor live in a respective directory title after the sensor name. Two types of scripts exist, the ```read_x.py``` script which will query the sensor once, and the ```r_poll_x.sh```, which repeatedly runs the sensor polling script. Note that these scripts use **environment variables** to streamline configuration/append system metadata to measurements.


## System Installation

| Step | Description | Command | 
| ---- | ----------- | ------- |
| 1 | Install necessary packages | ```apt install mosquitto mosquitto-clients sysstat redis python3-pil python3-pip git screen i2c-tools jq screen``` |
| 2 | Create system environment variables (used for sensor location, id, etc.) | 1. Download environment variables. 2. Run ```nano /etc/environment``` and fill in appropriate variables |
| 3 | Install initial python packages | ```pip3 install setuptools adafruit-python-shell redis numpy dotenv``` |
| 4 | Install Adafruit Blinka | ```wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py```<br> ```python3 raspi-blinka.py ```|
| 5 | Install Adafruit Sensor Python Packages | ```pip3 install adafruit-circuitpython-bme280 adafruit-circuitpython-TMP117 adafruit-circuitpython-ssd1306 adafruit-circuitpython-emc2101 adafruit-circuitpython-ads1x15 smbus2```
| 6 | Configure cronjobs | 1. Download cronjobs file. 2. Run ```crontab -e``` and enter file in. |

### Environment Variable Help

## Reading sensors