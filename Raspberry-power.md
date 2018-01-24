## 5V Power supply for the raspberry 
Pi 3 needs 2.5A @ 5V just for itself. 2A charger is absolute minimum for any Pi used this way.

## Power good LED on raspberry board

if the red Power low Led (pwr) goes active , it means voltage on the raspberry is below 4.6 volt. 
In Raspbarian OS, there will be displayed a yellow lightning in the top of the screen, to help user notice the low voltage detected on the Raspberry 5V supply.

It  means that current usage is too high in relation to Ampere rating on the power supply. You need a 5V supply with more Ampere rating, to avoid these low voltage warnings.
