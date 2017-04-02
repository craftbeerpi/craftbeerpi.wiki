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
***
### temperature is not be displayeded
in Hardware setup for temperature probes:
Do not leave the offset blank, set it to 0

***