GPIOs from the Reaspberry pi is used for controlling relays, these can be mechanical relays or SSR (Solid State Relays).
Both types is DC controlled from the PIO.

Note:
SSR relay can ONLY control an AC (Mains) voltage. (SSR have advantages in power handling 48A/230VAC etc.)
mechanical relays can control both AC/DC voltages.(10-12A/230VAC is common)

Both can be used to control mains voltage to a heater, motor or agitator etc.

The purpose of controlling the relays is that they control the devices needed to maintain a brew.
Heater, Agitaror, pump, cooler etc.

The relay or SSR is also used to isolate Mains voltages from the Raspberry PI.

Caution:
Mains is dangerous
* when working on wiering, disconnect mains
* take care not to touch mains signals
* make sure circuit stays dry
* secure high voltage lines/cables
* remember water is conductive with mains
