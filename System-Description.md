This low-cost air quality monitor is designed as a scalable, 2-part system that can be easily modified or upgraded as sensors or sensing needs evolve. This design is comprised of the **station box** which contains all sensors and necessary electronics, and the **calibration box**, which stores the reference gases needed for real-time calibrations. *If calibrations are not needed for the CO2 sensors, the system may be operated with only the station box*. For a detailed components list, please see the [System Supplies](https://github.com/usnistgov/lcs_nec_fieldStation/wiki/System-Supplies) section.

## Station Box

### Station Box Overview

Below are birds-eye images highlighting different components of the station box. Be sure to familiarize yourself with these components before assembling any station from scratch. Note that not all components are labeled or visible.

<img width="749" height="463" alt="stn_box_birdseye" src="https://github.com/user-attachments/assets/ea15ba35-063a-4a3f-8138-4c76b8f153e2" /> <br>
Birds-eye view of an assembled Generation 4 station (without the supporting SHT-31 external temperature/humidity probe).

<br>

<img width="648" height="386" alt="access_panel_birdseye" src="https://github.com/user-attachments/assets/e2ac2123-827b-4273-981a-1ec79e0ac6ef" /> <br>
Station bottom view

<br>

| Number | Component |
| ------ | --------- |
| 1 | 50W 12V power supply |
| 2 | 400/600 ppm calibration valves mounted to custom manifolds |
| 3 | 3-way switcher valve mounted to custom panel |
| 4 | Needle valve system flow rate control |
| 5 | (3) Senseair K96s with custom calibration caps | 
| 6 | Sensing Daugtherboard |
| 7 | Adafruit BME280 |
| 8 | Adafruit TMP117 |
| 9 | Connecting ribbon cable |
| 10 | Raspberry Pi Motherboard |
| 11 | I2C Screen and toggle button (non-operational) |
| 12 | RPI cooling fan |
| 13 | Raspberry Pi (mounted underneath motherboard) |
| 14 | Emergency shutdown button |
| 15 | Exhaust fan assembly |
| 16 | Intake fan assembly | 
| 17 | Station serial number badge |
| 18 | Station access panel |
| 19 | Bulgin Bucaneer USB connector |
| 20 | Bulgin Bucaneer HDMI connector |
| 21 | Ethernet cable gland (larger, can be capped if not used) |
| 22 | AUX cable gland (smaller, capped, currently not used) |
| 23 | External temperature/relative humidity sensor (for SHT-31) |
| 24 | SJWT power cord, 9ft |
| 25 | Larger cable gland, 120V power |
| 26 | Swagelok quick-connect bulkheads |


### Station Box Functionality

Current Generation 4 stations are designed to measure with the following sensors:
| Sensor | Parameter(s) Measured | Sensor Location |
| ------ | --------------------- | --------------- |
| TMP117 | Temperature | Stn. box |
| BME280 | Temperature/Pressure/Relative Humidity | Stn. box |
| SHT31 | Temperature/Relative Humidity | External rad. shield |
| K96 | CO2/Water Vapor | Stn. Box |

Generation 4 stations use the following on-board logic or GPIO pins for the following functionality:
| Functionality | Component or GPIO Pin |
| ------------- | --------- |
| Enclosure circulation fan control/measurement | EMC2303 (i2c addr. 0x2E) |
| RPi CPU fan control/measurement | EMC2303 (i2c addr. 0x2F) |
| Solenoid Valve 1 (400 ppm) control | GPIO 20 |
| Solenoid Valve 2 (600 ppm) control | GPIO 21 | 
| Solenoid Valve 3 (switcher) control | GPIO 12 |
| Status Screen toggle control | GPIO 06 |
| Emergency shutdown toggle | GPIO 13 |

Understanding that measurement needs and approaches may change over time, Generation 4 motherboards and daughterboards were designed dedicated headers for the following expansion capabilities:
* +12V/GND/GPIO pins to interface with a **custom board** to control a *diaphragm pump* for sampling line-based measurement approaches
* +12V/GND/i2c pins to interface with a **custom board** to mount/control *4 air quality sensors*

## Calibration Box

### Calibration Box Overview
![box_overview](https://github.com/user-attachments/assets/61f2da19-8b5d-4aab-b9e7-18872e11c938) <br>
Birds-eye view of an assembled Generation 4 calibration box

![access_panel](https://github.com/user-attachments/assets/e082fdde-17ec-48a5-8561-607eb9772f4c) <br>
Calibration box access panel

| Number | Component |
| ------ | --------- |
| 1 | Bulgin Buccaneer USB bulkhead (currently not used) |
| 2 | Aux 1 cord grip (currently not used) |
| 3 | Swagelok Quickconnect bulkheads | 
| 4 | Custom 3D printed access panel shroud |
| 5 | Aux 2 cord grip (currently not used) |

Note: At this point only the bulkheads are used on this panel. USB and panel connectors were intended to be used to monitor tank pressure and calibration box temperature.
