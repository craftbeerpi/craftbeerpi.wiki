## Remove control from Any Broser on the local network

(The RaspBerry PI , need to be connected to the network for it to work.)
Because CraftBeerPi works as a webserver, this is possible.

1. On the Raspberry PI, in a terminal window: write "ifconfig -a" 
2. locate internal IP address under "inet addr:" example 192.168.1.97

3. In any Browser inside you're local network type: "http://192.168.1.97:5000"

This will allow remote control from a laptop or Tablet. 
Some users have integrated a tablet in their setups, thereby no mouse or keyboard is needed.
