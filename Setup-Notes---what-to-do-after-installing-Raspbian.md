
After installing Raspbian from the Noobs card, there are a number of steps that I find make the Pi more usable.

To be able to connect to Wifi, enable the the WLAN0 interface if not enabled by default.
(https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

Open the wpa-supplicant configuration file in a text editor (vi or Nano):

`vi /etc/wpa_supplicant/wpa_supplicant.conf`

Go to the bottom of the file and add the following:

```
network={`
    ssid="The_ESSID_from_earlier"
    psk="Your_wifi_password"
}
```

If this isn't automatically picked up after a few seconds then manually restart the wireless interface (normally wlan0)
```
sudo ifdown wlan0
sudo ifup wlan0
```
Use `ifconfig wlan0` to check if the Pi now has an IP address - if the `net addr` has an address by it, the device is connected to the network.

###To be able to run 'ping' without sudo
For some reason Ping required sudo access in the latest Raspbian (installed December 2015). Changing permission of the ping executable solved the problem. If you get this response _ping: icmp open socket: Operation not permitted_ then try these
`chmod 4755 /bin/ping` - seems to work until the next reboot.

To make it permanent, use the *setcap* command: `sudo setcap 'cap_net_raw=+ep' /bin/ping`

###To be able to ping Windows PCs by Name:
```
sudo apt-get update
sudo apt-get install winbind
sudo apt-get install libnss-winbind
sudo vi /etc/nsswitch and append 'wins' after 'files''
```

###Alias vi to vim 
Habit - use 'vim' all the time so save my sanity I alias vim to vi
`vi ~.bashrc`
Add `alias vim="vi"`

###Change Hostname from default `raspberrypi`
Launch the raspi-config utility
`sudo raspi-config`
Select *Advanced Options*, then *Hostname*
_Note any characters after period '.' are ignored - so 'rpi2.02' was treated as 'rpi2' whereas 'rpi2-01' was fine_
_*Make sure you've made a note of the new hostname*_

###Change the password for the *pi* default user
Launch the raspi-config utility
`sudo raspi-config`
Option 2 - Change User Password
This will drop you out to the terminal session prompting you for a new password.

###Install xrdp for remote desktop
`sudo apt-get install xrdp`
Once this is done, you can reboot the pi, disconnect it from the keyboard and the monitor, and use a remote desktop client (Remote Desktop (Windows)), Remmina (Ubunto Linux)). This releases 2 USB ports for more interesting items such as the Polulu servo controller.

####Install modified keyboard mapping file for xrdp
The xrdp package does not come with a UK keyboard mapping file. You could generate one but it'll have some incorrect keys. But Robin who writes the blog **Component Parts** has generated one that works well. His post [Fixing UK keyboard mapping for Xrdp](http://component-parts.blogspot.co.uk/2012/08/fixing-uk-keyboard-mapping-for-xrdp.html) describes how to download the file and where to install it. It is also saved in this repo.