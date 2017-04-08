GPIOs [General Purpose Input/Output] pin from the Reaspberry pi is used for controlling relays, these can be mechanical relays or SSR (Solid State Relay).
Both type of relays is DC controlled by the PIOs from the Reaspberry pi.

### SSR relay 
* PIO can directly control the SSR
* ONLY control an AC (Mains) voltage.
* SSR have advantages in power handling 40A/230VAC etc.
* SSR needs a heatsink mounted on the SSR for the heater, to prevent it from getting too hot. 
* SSR have in general a LED on the relay that light up, when SSR is activated.

### Mechanical relays 
* PIO can not directly control the Relay, a driver IC or transistor must be used. (ULM2803 etc.)
* Addon boards with relay and driver is available for Raspberry or Arduino, with screw terminals.
* Addon boards usually have an opto coupler and a transistor to drive the relay. 
* control both AC and DC voltages.
* typical spec. 10A to 16A/230VAC


Both relay types can be used to control mains voltage to a heater, motor or agitator etc.

The purpose of controlling the relays is to control the devices needed to maintain a brew, and keep a constant temperature set as target. The regulation try to predict temperature so it is as precise as possible.
 
Relays can also be used to control : Heater, Agitator, pump, cooler etc.

The SSR/relay also function as isolation between Mains voltage and the Raspberry PI.

Note: If you want to avoid using Relay or SSR look at the "Gembird" section in the wiki menu.

### Power / current you need
If you have a 2000 Watt heater, and the mains voltage in you're country is 230V AC.
Then the current the heater need is 2000W / 230V AC = 8.7 Ampere

### Caution working with mains:

* when working on wiring, always disconnect mains
* take care not to touch mains signals
* make sure all circuits stays dry
* secure high voltage lines/cables
* remember water is conductive (mains)
* Use a circuit breaker in you're setup