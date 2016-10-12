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

## Servoblaster for PWM of servoengines(camera movement)

The raspberry pi by default only has 1 pwm by hardware. In order to use with precision the servoengines (without shakes), it is required to employ at least 2 pwm pins. A library called servoblaster is used for this purpose. Once downloaded, it is required to go to the path and then type: 

> sudo ./servod --p1pins=7,11,0,0,0,0 --invert --min=50 --max=250

The pinout used for servoEngines are then pin 7 for servoEngine 1 and pin 11 for servoEngine 2. The pwm are inverted by design. 
This command is required in order to move the camera. It is needed to be used before the java program runs. 
In order to automatize the process, the file rc.local is updated to include the servoblaster implementation


sudo nano /etc/rc.local

Add before exit0 the following line: 
> su pi -c 'sudo /home/pi/Pioneer/ServoBlaster/user/servod --p1pins=7,11,0,0,0,0 --invert --min=50 --max=250 &'

## Camera Streaming

----------NETCAT AND MPLAYER--------------

RASPBERRY:

    > /opt/vc/bin/raspivid -t 0 -w 300 -h 300 -hf -fps 20 -o -n - | nc <IP-OF-THE-COMPUTER> <port number to comunicate to>

COMPUTER:

    > <netcat executable file path> -L -p <port number to comunicate on> | <mpalyer executable file path> -vo direct3d -vf-add flip -fps 24 -cache 2048 -