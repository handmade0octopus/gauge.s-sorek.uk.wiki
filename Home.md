Welcome to the Gauge.S documentation page.

Basic single button controls are as follows:
* Single press - advance to next parameter.
* Double press - go back to previous parameter.
* Long press - change currently active grid screen.
* Triple press - change currently active grid screen mode.
* Very long press - enter menu - single/double press to advance/go back, long press to accept, very long press to exit menu.
* Keep button pressed for 20s - reset device.

Please watch video before using this Repository:

[![Gauge.S](https://img.youtube.com/vi/v5P81D6qujs/0.jpg)](https://youtu.be/v5P81D6qujs)

https://youtu.be/v5P81D6qujs

***

# PCB pinout
Depending on your PCB version, it varies slightly in terms which FW version you are able to run.

All pins are marked on PCB, here is list of PCB pins with their respective name you can find on the board itself.

## Basic pins
* 12V - is for positive voltage
* GND - is ground plane connected to chassis ground
* K - is K-line connection for getting data from ECU
* CAN L/H - low and high pin of CAN bus
* EC - it's "button" pin to control the device

## Analog pins
* A1 - A4 - those pins are 0-5v tolerant pins used along with voltage divider consisting of 1k Ω input and 2.2k Ω resistor combo.

Please mind for 4.0v PCBs and newer only A1-A2 pins will be 0-5v tolerant and A3-A4 pins will be 0-3.3v tolerant with 4.7k Ω pullup perfect to use with various temperature sensors.

## Extra pins
* EA - special IO pin, it's usage is explained in configuration section
* EB - in most cases it's GPS RX pin for reading external GPS unit
* SCL, SDA - those pins are used for I2C bus, used for external Accelerometer ADXL345 or smaller I2C screen on E46 cluster

Versions of PCB stating v3.4 and newer don't need external resistor soldering, they also have different cables so look at markings at PCB "EC" means button.
[![Gauge.S PCB](https://i.imgur.com/QaCNiI1.jpg)](https://youtu.be/v5P81D6qujs)

### ALWAYS LOOK ON WHAT IT SAYS ON PCB WHEN CONNECTING TO THE CLUSTER NOT AT THE WIRE COLOURS!
White connector on E36 cluster pinout
![White connector on E36 cluster](https://github.com/handmade0octopus/gauge.s-sorek.uk/blob/master/documents/E36/cluster_white_connector.jpg?=raw=true)

# Configuration
## [Main configuration](main-config)
## [Parameters configuration](Parameters-config)
## [Configurations for different ECUs (definitions)](https://github.com/handmade0octopus/gauge.s-sorek.uk/tree/master/definitions)

# [Plug-in devices](Plug-in-devices-&-common-sensors)