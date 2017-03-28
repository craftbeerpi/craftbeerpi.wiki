# Configure client "iSpindle" (iSpindel: firmware 4+, CBP 2.2+) to send data to CBP:
Assuming your CBP is already installed and configured  with **hydrometer branch** (git clone -b hydrometer https://github.com/Manuel83/craftbeerpi.git)

1. Set iSpindel  in configuration mode (press reset).
1. Select CBP as a backend.  
1. Enter CBP Server IP.
1. Set interval (for testing purposes you could configure something more frequent like 10sec)
1. Save your settings. (Your spindle will reboot).
1. iSpindel will register itself automatically in CBP.


# How to check if connection CBP <-> iSpindel is working:
1. Connect to Raspberry running CBP, using ssl , navigate to folder ~/craftbeerpi/log and search for file named  `S_1.templog`. If it is there, connectivity is good.
1. Check if there are regular updates using `tail -f ./S_1.templog` 
1. Connect with serial/USB to your iSpindle and check serial output using arduino "serial monitor" or "putty" configured for COMX:
>     calling DTCraftbeepPi 
>     genericHTTP: posting
>     POST /api/hydrometer/v1/data HTTP/1.1
>     Host: 192.168.X.X
>     User-Agent: XXXXXXXX
>     Connection: close
>     Content-Type: application/json
>     Content-Length: 86


# How to configure CBP - simple info fermentation page with last values :
1. Open CBP web interface (http://IP:5000)
1. Select "fermentation" tab and select "+"
1. In "fermenter  configuration" window give name and select your iSpindel from "hydrometer" section.

# How to configure fermentation graphs in CBP (Temperature, Battery, Plato (calculated from tilt)):
(NEED HELP HERE)
So far only available is: 
https://github.com/universam1/iSpindel/issues/3#issuecomment-264492636

# iSpindel location:
https://github.com/universam1/iSpindel/blob/master/index.md
