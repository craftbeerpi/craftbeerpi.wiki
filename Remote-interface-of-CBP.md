### IOS: (control over WLAN via Ipad or Iphone)
use the CraftBeerPI APP from the APP store [Link](http://web.craftbeerpi.com/ios/)

### Alternatively use any browser via WLAN/LAN (see below)
---

## using any browser on you're local network to control CBP
(over WLAN or LAN)

Because CraftBeerpi works as a web-server at port 5000, if you know the local IP address you can log onto it from any browser.

The easy way to find local IP adress is to click on the network arrow-up-down symbol on top of the Rasbarian mainscreen.

The terminial way: 

On the RaspBerryPI write the following command in a Terminal window

`ifconfig -a`
From this find the local IP adress: 192.168.1.110 (just an example)

In any browser on local network, just use
`192.168.1.110:5000` (example)

Several users use tablets in their setup to control CBP over WLAN, with a cool screen with touch capability.

### Kiosk mode

When using remote interface via a browser, there is ways to make the browser less visible.

This is called kiosk mode.
A tutorial video can be found https://www.youtube.com/watch?v=QDgjEj4sOMQ
