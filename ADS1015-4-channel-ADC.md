[ADS1015 Datasheet](http://www.ti.com/lit/ds/symlink/ads1015-q1.pdf)

## Connecting to ESP8266

ADS1015 pin | Signal | ESP8266 pin
--- | --- | ---
1|ADDR|GND
3|GND|
8|VDD|
9|SDA|GPIO0
10|SCL|GPIO2

## Connecting to Banana Pi / Raspberry Pi

ADS1015 pin | Signal | Banana / Raspberry Pi pin | CON3  / J8 pin
--- | --- | --- | ---
1|ADDR|GND|6
3|GND|GND|6
8|VDD|3V3|1
9|SDA|SDA|3
10|SCL|SCL|5
