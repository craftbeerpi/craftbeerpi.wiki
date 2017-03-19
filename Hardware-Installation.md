### Raspberry PI GPIO basic specifications

GPIO ports on the Raspberry PI is used for control signals for Craftbeer PI.

GPIO source or sink 2 to 16 mA (programmable in 2mA steps)

GPIO total current capacity of 50 mA (for all the ports)

GPIO 3 & 5  : Used for I2C bus, have 1K8 PU to +3V3 on RPI itself.

Output Pins:
As an output GPIO pin, the user bears full responsibility for current limiting. There is no
current limiting provided. When the output pin is in the high state, as a voltage source, it
tries to supply 3.3 V (within the limits of the transistor).
If this output is shorted to ground (worst case), then as much current as can be
supplied will flow. This will lead to permanent damage of the raspberry PI.
