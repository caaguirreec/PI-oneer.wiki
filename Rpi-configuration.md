## Autostart Java Client

Create the file PionerLedBootAdvisor.desktop and write: 

> [Desktop Entry]
> Name=PioneerLedBootAdvisor
> Exec= sudo java -jar /home/pi/NetBeansProjects/Pioneer/dist/Pioneer.jar
> Type=Application

To create the autostart file, follow the instructions : 

A. Create a .desktop file in .config folder: 
$ cd /home/pi/.config
$ mkdir autostart
$ cd autostart

B. Copy the file PioneerLedBootAdvisor.desktop into the autostart folder.



After typing, press “Ctrl + O” to save and press “Ctrl + X” to quit nano.
After reboot, the program will autostart when raspberry pi start up.

To cancel the execution, use top command and identify the PID for the java app (starts with java), then use the kill command:
$ top
(locate the PID that starts with java)
$ sudo kill <PID#>

## Autostart JavaScript Server
The server must be located at the address defined in the file rc.local

sudo nano /etc/rc.local

Add before exit0 the following line: 


> su pi -c 'node /home/pi/Pioneer/PioneerServer/bin/www  < /dev/null &'

## Static IP configuration 

copy the content of file interfaces into the path

interfaces: 

> auto lo
> iface lo inet loopback

> iface eth0 inet manual


> allow-hotplug wlan0
> iface wlan0 inet static
> wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
> address 192.168.3.11
> netmask 255.255.255.0
> gateway 192.168.3.254
> wpa-ssid "VE_RD_L2"
> wpa-psk "X62489003197A3128MNQ"
> dns-nameservers 8.8.8.8




/etc/network/interfaces 

Then 

sudo reboot


## Camera Streaming
----------NETCAT AND MPLAYER--------------


COMPUTER:
>[netcat executable file path] -L -p [port number to communicate on] | [mplayer executable path] -vo direct3d -fps 24 -cache 512 -
>"C:\Users\Cesar\Downloads\nc.exe" -L -p 2222 | "C:\Users\Cesar\Downloads\MPlayer-x86_64-r37853+g6d7f566\mplayer.exe" -vo direct3d -fps 24 -cache 512 -

RASPBERRY:

    >/opt/vc/bin/raspivid -t 0 -w 300 -h 300 -hf -fps 20 -o - | nc <IP-OF-THE-COMPUTER> 2222

    ><netcat executable file path> -L -p <port number to comunicate on> | <mpalyer executable file path> -fps 40 -cache 2048 -