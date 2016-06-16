#Welcome to the PI-oneer wiki!
This project is designed to explore and monitor spaces with a beautiful and autonomous robot-car called PI-oneer. The main goal is to control the PI-oneer through internet while it returns data acquired from it's environment using a wide set of sensors. Moreover, the PI-oneer must have the capability to self explore the environment around it using machine learning algorithms.
To this, the PI-oneer is equiped with a Raspberry PI as it's brain and it has two engines to control the navigation. As for the sensors, it holds a HD camera, Microphone and Ultrasound sensors, among others. The system architecture is based on a User-Server-Client relationship, which comunicate using REST services and Pipes through a wifi network. 

<p align="center">
<img src="https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/architecture2.png" width="500">
</p>

Initially, Server and Client are located in the Raspberry, however, the Server can be easily moved to a more powerfull machine when the computational cost of the autonomous thinking increases.

#User
We name as User the person who controls the PI-oneer through a web-site or a mobile app. The User controls the two engines  of the PI-oneer by pressing navigation buttons. Besides, he sees in real time the sensors information and can control two servo-motors, which are attached to the camera, to have different view perspectives.

#Server 
The Server has several functionalities, initially, it hosts the website which has the navigation buttons and 
Javascript and NodeJS as server is the choice of us, as developers, just because it looked fun, and indeed it is!. Also, it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/structure.png)

#Client
For this section, Java is employed. The client listens the server through an active REST service and according to changes in it, controls the Pinout and the USB ports of the raspberry to manage the active devices (engines, servos, etc.), allowing a remote control of the PI-oneer through a web page. (Stage 1)
We use Netbeans as IDE.  

The navigation of the PI-oneer is performed by two engines connected to two H-bridges respectively and a free roller wheel. The physic connection to control the two H-bridges from the raspberry pinout is as follows: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/gpioconnectionscheme.png)

We added an advisory led to indicate when the application is working and listenning the server orders. If the led is toggling, then the Java Client application is running successfully and ready to go. 

Both, the server and the client are operational automatically with the boot of the raspberry. 




