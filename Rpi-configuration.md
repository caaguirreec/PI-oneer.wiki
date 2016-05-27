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


> su pi -c 'node /home/pi/PioneerServer/bin/www  < /dev/null &'
