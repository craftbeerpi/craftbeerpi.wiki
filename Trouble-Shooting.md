### Temperature log window stops showing 
Apply for: CraftBeer2.2

* Solution : delete corrupted temperature LOG file(s).

* backup the log files if needed first

* delete log files :
* navigate to :        
`/home/pi/craftbeerpi/log`
* delete log files:    
`rm *.templog`

now refresh the browser with CBP. (press F5)

You can do this in a terminal window, but also via the file explorer.

You can also do this automated on every reboot of the raspberry:

Edit the `/etc/rc.local file` (`sudo nano /etc/rc.local`) and insert before "exit 0" following line:

`sudo rm /home/pi/craftbeerpi/log/*.templog`

***
### temperature is not displayed
in Hardware setup for temperature probes:
Do not leave the offset blank, set it to 0. (if left blank it prevent proper operation) 

***
### Temperature sensors not shown/recognized 

On the raspberry in: /boot/config.txt

The following lines need to be present, if not add them manually.

(It can happen that the config.txt is damaged, or replaced unintentionally, It means that the GPIO used for temperature sensors bus is GPIO04)

`# CraftBeerPi 1-wire support`

`dtoverlay=w1-gpio,gpiopin=4,pullup=on `

***

### Check if Temperature sensors is recognized by Raspberry

Check if the temperature sensors are found by the Raspberry Pi OS. 

For each sensor a folder get created under `/sys/bus/w1/devices` on the Raspberry Pi.
The folder name is the sensor id.
***
### In case temperature is not shown (fix database file corrupted)

delete the `craftbeerpi.db` file in the craftbeerpi directory and run install.sh again. 
Then set up probes up again. 

Sometime the database can be corrupted by trying to assign a temp device that doesn't have a probe assigned to it.

### steps not working correctly

User input (not confirmed): don't have åäö in step names. I noticed that the script has some bugs in handling some special characters.