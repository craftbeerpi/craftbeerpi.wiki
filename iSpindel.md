# Configure client iSpindle (firmware 4+) to send data to CBP:
1. Set iSpindle  in configuration mode (press reset)
1. Select CBP as backend
1. Enter Server IP.
1. Save


# How to check if connection CBP <-> iSpindel is working:
1. Connect to Raspberry running CBP, using ssl , navigate to folder ~/craftbeerpi/log and search for file named  `S_1.templog`. If it is there, connectivity is good.
1. you could also check if there are updates using tail `-f ./S_1.templog`in time frame configured on your iSpindel
1. Alos you could connect with serial to your iSpindle and check for serial logs:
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


