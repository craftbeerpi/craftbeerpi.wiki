The Kiosk Mode requires that CraftBeerPI is start at boot. Make sure that SSH is still enabled otherwise its not possible remove this kiosk mode.

sudo raspi-config
Change your boot to desktop environment. This will start-up the GUI instead of the CLI and automatically will login to user 'pi'.

Install Chromium Browser

`sudo apt-get install chromium`
Change startup Config

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`
Change the file that it looks like this

`@lxpanel --profile LXDE`
`@pcmanfm --desktop --profile LXDE`
`@xset s off`
`@xset -dpms`
`@xset s noblank`
`@sed -i 's/"exited_cleanly": false/"exited_cleanly": true/' ~/.config/chromium/Default/Preferences`
`@chromium --noerrdialogs --kiosk http://localhost:5000 --incognito`
Reboot the Raspberry PI

sudo reboot