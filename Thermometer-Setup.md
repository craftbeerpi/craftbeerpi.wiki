## Temperature Sensor placement / type

CraftbeerPi uses DS1820/DS18B20/DS18S20 thermometer sensors. Several sensors is supported.
It uses one GPIO on the Raspberry PI to read the temperature sensors.
Note that a pull-up resistor is required, on the data/PIO line. 
The sensor have three terminals: 
* Supply voltage : 3.3 V (usually RED wire color)
* data line              (usually WHITE or YELLOW wire color)
* Ground                 (usually BLACK wire color)

These sensors is usually mounted inside a thermowell mounted in the kettle.
 [(Thermowell example)](https://www.aliexpress.com/item/UST028-NPT-1-2-Thermowell-Immersion-Sleeve-Pocket-Stainless-Steel-304-for-Max-8mm-OD-Wire/32695736495.html?shortkey=VNr63Uvm&addresstype=600)
In case fermenting mode is used, it is mounted in the fermenter or fridge.

GPIO04 is used for this function, on the official connection board. For CHIP, LCD-D2 is used.

Note that thermal grease in the thermowell will help to qucikly let temperaure changes in the kettle to be detected, so this makes the regulation better/faster.

Avoid any air between the sensor and the liquid you want to measure on.(Better regulation)

Note: Do not leave the offset blank, set it to 0. (if not the temperature might not be displayed)

## Sensor error codes

* 0   = data line or GND missing. Check connection
* 85  = internal sensor error. Maybe the cable is too long
* -127 = No supply voltage. Missing VSS
