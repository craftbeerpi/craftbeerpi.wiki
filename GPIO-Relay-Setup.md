GPIOs [General Purpose Input/Output] pin from the Reaspberry pi is used for controlling relays, these can be mechanical relays or SSR (Solid State Relay).
Both type of relays is DC controlled by the PIOs from the Reaspberry pi. (via a driver or transistor, to protect the PIO)

### SSR relay 
* PIO can directly control the SSR
* ONLY control an AC (Mains) voltage
* SSR have advantages in power handling 40A/230VAC etc.
* SSR needs a heatsink mounted on the SSR for the heater, to prevent it from getting too hot. 
* SSR have in general a LED on the relay that light up, when SSR is activated.
* example of SSR with heatsink https://www.amazon.com/DC-AC-Solid-State-Relay-Heatsink/dp/B005K2IXHU

### Mechanical relays 
* PIO can not directly control the Relay, a driver IC or transistor must be used. (ULM2803 etc.)
* Addon boards with relay and driver is available for Raspberry or Arduino, with screw terminals.
* Addon boards usually have an opto coupler and a transistor to drive the relay. 
* Can control both AC and DC voltages.
* typical spec. 10A to 16A/230VAC
* example of relay board 10A/250V https://www.sainsmart.com/arduino-pro-mini.html


Both relay types can be used to control mains voltage to a heater, motor , agitator, fridge compressor etc.

The purpose of controlling the relays is to control the devices needed to maintain a brew, and keep a constant temperature set as target. The regulation try to predict temperature so it is as precise as possible.
 
The SSR/relay also function as isolation between Mains voltage and the Raspberry PI.

Note: You can also purchase an finished AC mains socket, that have relays included and is controlled via USB.
This is the most simple way of controlling mains. look at the "Gembird" section in the wiki menu.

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



### Working with CHIP GPIO

When working with CHIP GPIO, use the following table for GPIO pins:


CHIP (Name) | PocketCHIP/CHIP Pro Name | CHIP Key 

TWI1-SDA | KPD-I2C-SDA | U13_9 

TWI1-SCK | KPD-I2C-SCL | U13_11

LCD-D2 | UART2-TX | U13_17

PWM0 | PWM0 | U13_18

PWM1 | PWM1 | EINT13

LCD-D4 | UART2-CTS | U13_19

LCD-D3 | UART2-RX | U13_20

LCD-D6 | LCD-D6 | U13_21

LCD-D5 | UART2-RTS | U13_22

LCD-D10 | LCD-D10 | U13_23

LCD-D7 | LCD-D7 | U13_24

LCD-D12 | LCD-D12 | U13_25

LCD-D11 | LCD-D11 | U13_26

LCD-D14 | LCD-D14 | U13_27

LCD-D13 | LCD-D13 | U13_28

LCD-D18 | LCD-D18 | U13_29

LCD-D15 | LCD-D15 | U13_30

LCD-D20 | LCD-D20 | U13_31

LCD-D19 | LCD-D19 | U13_32

LCD-D22 | LCD-D22 | U13_33

LCD-D21 | LCD-D21 | U13_34

LCD-CLK | LCD-CLK | U13_35

LCD-D23 | LCD-D23 | U13_36

LCD-VSYNC | LCD-VSYNC | U13_37

LCD-HSYNC | LCD-HSYNC | U13_38

LCD-DE | LCD-DE | U13_40

UART1-TX | UART-TX | U14_3

UART1-RX | UART-RX | U14_5

LRADC | ADC | U14_11

XIO-P0 | XIO-P0 | U14_13

XIO-P1 | XIO-P1 | U14_14

XIO-P2 | GPIO1 | U14_15

XIO-P3 | GPIO2 | U14_16

XIO-P4 | GPIO3 | U14_17

XIO-P5 | GPIO4 | U14_18

XIO-P6 | GPIO5 | U14_19

XIO-P7 | GPIO6 | U14_20

AP-EINT1 | KPD-INT | U14_23

AP-EINT3 | AP-INT3 | U14_24

TWI2-SDA | I2C-SDA | U14_25

TWI2-SCK | I2C-SCL | U14_26

CSIPCK | SPI-SEL | U14_27

CSICK | SPI-CLK | U14_28

CSIHSYNC | SPI-MOSI | U14_29

CSIVSYNC | SPI-MISO | U14_30

CSID0 | D0 | U14_31

CSID1 | D1 | U14_32

CSID2 | D2 | U14_33

CSID3 | D3 | U14_34

CSID4 | D4 | U14_35

CSID5 | D5 | U14_36

CSID6 | D6 | U14_37

CSID7 | D7 | U14_38
