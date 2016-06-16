#Welcome to the PI-oneer wiki!
This project is designed to explore and monitor spaces with a beautiful and autonomous robot-car employing a Raspberry PI as brain. The architecture is based on a User-Server-Client relationship which comunicate using REST services and Pipes through a wifi network. Initially, server and client are located in the raspberry, however, the server can be easily moved to a more powerfull machine when the computational cost of the autonomous thinking increases.

<img src="https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/architecture2.png" width="48">
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/architecture2.png)

#Server 
Javascript and NodeJS as server is the choice of us, as developers, just because it looked fun, and indeed it is!. Also, it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/structure.png)

#Client
For this section, Java is employed. The client listens the server through an active REST service and according to changes in it, controls the Pinout and the USB ports of the raspberry to manage the active devices (engines, servos, etc.), allowing a remote control of the PI-oneer through a web page. (Stage 1)
We use Netbeans as IDE.  

The navigation of the PI-oneer is performed by two engines connected to two H-bridges respectively and a free roller wheel. The physic connection to control the two H-bridges from the raspberry pinout is as follows: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/gpioconnectionscheme.png)

We added an advisory led to indicate when the application is working and listenning the server orders. If the led is toggling, then the Java Client application is running successfully and ready to go. 

Both, the server and the client are operational automatically with the boot of the raspberry. 




