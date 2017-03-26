# Configure client "iSpindle" (iSpindel: firmware 4+, CBP 2.2+) to send data to CBP:
Assuming your CBP is already installed and configured  (git clone -b hydrometer https://github.com/Manuel83/craftbeerpi.git)

1. Set iSpindle  in configuration mode (press reset)
1. Select CBP as a backend  
1. Enter CBP Server IP.
1. Set interval (for testing purposes you could configure something more frequent like 10sec)
1. Save your settings. (Your spindle will reboot)


# How to check if connection CBP <-> iSpindel is working:
1. Connect to Raspberry running CBP, using ssl , navigate to folder ~/craftbeerpi/log and search for file named  `S_1.templog`. If it is there, connectivity is good.
1. you could also check if there are updates using tail `-f ./S_1.templog`in time frame configured on your iSpindel:

`2017-03-26 08:05:37,25.87,-17.9,4.14`
`2017-03-26 08:05:44,25.87,-17.88,4.13`
`2017-03-26 08:05:53,25.87,-17.9,4.14`
`2017-03-26 08:06:00,25.87,-17.86,4.13`
`2017-03-26 08:06:06,25.87,-17.89,4.14`

1. Also you could connect with serial/USB to your iSpindle and check for serial logs which look like this:
`calling DTCraftbeepPi `
`genericHTTP: posting`
`POST /api/hydrometer/v1/data HTTP/1.1`
`Host: 192.168.X.X`
`User-Agent: XXXXXXXX`
`Connection: close`
`Content-Type: application/json`
`Content-Length: 86`


# How to configure CBP:
1. Open CBP web interface (http://IP:5000)
1. Select "fermentation" tab and select "+"
1. In "fermenter  configuration" window give name and select your iSpindlel from "hydrometer" section.


