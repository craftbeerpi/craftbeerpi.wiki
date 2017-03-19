# Sensor errors

* 0   = data line or GND missing. Check connection
* 85  = internal sensor error. Maybe the cable is too long
* -127 = No supply voltage. Missing VSS


## Temperature Sensor placement / type

CraftbeerPi uses DS18B20 thermometer sensors. Upto 3 pcs. is supported.
It uses one GPIO on the Raspberry PI to send/recieve data serially to/from the temperature sensors.

These sensors is usually mounted inside a thermowell mounted in the kettle.
In case fermenting mode is used, it is mounted in the fermenter or fridge.