[DS18B20 Datasheet](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)

## Connecting to ESP8266

DS18B20 pin|Signal|ESP8266 pin
---|---|---
1|GND|
2|DQ|GPIO0
3|VDD

Connect a 4.7k resistor between DQ and VDD

## Connecting to Raspberry Pi

DS18B20 pin|Signal|RPi
---|---|---
1|GND|
2|DQ|GPIO4
3|VDD

Add to /boot/config.txt:

    dtoverlay=w1-gpio`


Load w1-gpio and w1-therm modules

    sudo modprobe w1-gpio
    sudo modprobe w1-therm