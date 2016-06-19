#Welcome to the PI-oneer wiki!
The system architecture is based on a User-Server-Client relationship, which comunicate using REST services and Pipes through a wifi network. 

<p align="center">
<img src="https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/architecture2.png" width="500">
</p>

#User
We name as User the person who controls the PI-oneer through a web-site or a mobile app. The User controls the two engines  of the PI-oneer by pressing navigation buttons. Besides, he sees in real time the sensors information and can control two servo-motors, which are attached to the camera, to have different view perspectives.

#Server 
The Server is the component in charge of the interaction between the User and the Client, which is the program in the Raspberry-PI (further explained). The server has the following funtionalities:

* Hosts the website holding the navigation buttons and the video canvas. 
* Posts the corresponding REST service to the client when the User presses a navigation button or sends a command. 
* Receives through a REST service the information from the sensors and displays it in the website. 
* Receives through pipes the video captured by the HD camera and the audio captured by the microphone installed in the PI-oneer and reproduces such information in the website. 
* Sends the audio recorded by the User to the Client through a pipe.
* Processes the information of the sensors, the HD camera and the microphone and using machine learning algorithms takes decisions to self explore it's environment. 
  
For the programming language, Javascript and NodeJS are our choices, just because it looked fun, and indeed it is!. Also, it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

Initially, Server and Client are located in the Raspberry, however, the Server can be easily moved to a more powerfull machine when the computational cost of the autonomous thinking increases.

#Client
For this section, Java is employed. The client listens the server through an active REST service and according to changes in it, controls the Pinout and the USB ports of the raspberry to manage the active devices (engines, servos, etc.), allowing a remote control of the PI-oneer through a web page. (Stage 1)
We use Netbeans as IDE.  

The navigation of the PI-oneer is performed by two engines connected to two H-bridges respectively and a free roller wheel. The physic connection to control the two H-bridges from the raspberry pinout is as follows: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/gpioconnectionscheme.png)

We added an advisory led to indicate when the application is working and listenning the server orders. If the led is toggling, then the Java Client application is running successfully and ready to go. 

Both, the server and the client are operational automatically with the boot of the raspberry. 




