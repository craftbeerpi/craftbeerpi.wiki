# Installation

## Raspberry PI OS 
As a base you need some operating system on your Raspberry PI.
We recommand to use Raspbian (Noobs). 
Here you will find the guide to install Raspbian
https://www.raspberrypi.org/help/noobs-setup/
Please select Raspbina as operating system.
## CraftBeer PI Installation

The installation of CraftBeerPI is quite simple.

1. Clone the project code to your Raspberry PI.
2. Run the installation script of CraftBeerPI and follow the instructions
3. Restart your Raspberry PI.

### Clone the source code from github
Clone CraftBeerPI from GitHub. Open the shell on your Raspberry PI and type the follwing command.
`git clone https://github.com/Manuel83/craftbeerpi.git`
### Seutp Script
After cloning the program to your Raspberry PI you just have to run the install.sh script. The script will guide you through the installation process.

`sudo ./install.sh`

### Automatic start after boot

As part of the installation you will be ask if you like to start CraftBeerPI after boot automatically. If you have selected this at the first installation just run the installation again and select 'y' when you are ask if CraftBeerPI should start after boot.

### Start the Server manually

`sudo python runserver.py`

The app is now avaibale under the following URL : http://<SERVER_IP>:5000 