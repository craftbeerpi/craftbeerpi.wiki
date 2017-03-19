GPIOs from the Reaspberry pi is used for controlling relays, these can be mechanical relays or SSR (Solid State Relay).
Both types is DC controlled by the PIOs from the Reaspberry pi.

### SSR relay 
* PIO can directly control the SSR
* ONLY control an AC (Mains) voltage.
* SSR have advantages in power handling 40A/230VAC etc.
* SSR needs a heatsink mounted on the SSR for the heater, to prevent it from getting too hot. 
* SSR have in general a LED on the relay that light up, when SSR is activated.

### Mechanical relays 
* PIO can not directly control the Relay, a driver IC or transistor must be used. (ULM2803 etc.)
* control both AC and DC voltages.
* typical spec. 10A to 16A/230VAC
* Addon boards with relay and driver is available for Raspberry or Arduino, with screw terminals.

Both relay types can be used to control mains voltage to a heater, motor or agitator etc.

The purpose of controlling the relays is to control the devices needed to maintain a brew.
Heater, Agitator, pump, cooler etc.

The SSR/relay also function as isolation between Mains voltage and the Raspberry PI.

### Caution working with mains:

* when working on wiring, always disconnect mains
* take care not to touch mains signals
* make sure all circuits stays dry
* secure high voltage lines/cables
* remember water is conductive with mains