#Welcome to the PI-oneer wiki!

#System architecture
The system architecture is based on a User-Server-Client relationship, which comunicate using REST services and Pipes through a wifi network. 

<p align="center">
<img src="https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/architecture2.png" width="500">
</p>

##User
We name as User the person who controls the PI-oneer through a web-site or a mobile app. The User controls the two engines  of the PI-oneer by pressing navigation buttons sent by TCP to the server (Link (1) in the figure). Besides, it recieves by TCP (Link(2)) in real time the sensors information and can send control commands to two servo-motors (Link (1)), which are attached to the camera, to have different view perspectives.

##Server 
The Server is the component in charge of the interaction between the User and the Client. Being the last the program in the Raspberry-PI (further explained). The server has the following funtionalities:

* Hosts the website holding the navigation buttons and the video canvas. 
* Posts the corresponding REST service to the client when the User presses a navigation button or sends a command (Link (3)). 
* Receives through a REST service the information from the sensors and displays it in the website (Link (4)). 
* Receives through pipes the video captured by the HD camera and the audio captured by the microphone installed in the PI-oneer and reproduces such information in the website (Link (5) and (6)). 
* Sends the audio recorded by the User to the Client through a pipe (Link (7)).
* Processes the information of the sensors, the HD camera and the microphone and using machine learning algorithms takes decisions to self explore it's environment. 
  
For the programming language, Javascript and NodeJS are our choices because it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

Initially, the Server is located in the Raspberry, however, it can be easily moved to a more powerfull machine when the computational cost of the autonomous thinking increases.

##Client
The client corresponds to the component inside the PI-oneer's brain, the Raspberry. It controls the Pinout and the USB ports of the Raspberry to manage the active devices (engines, servos, etc.) according the REST services published by the Server (Link(3)). It also records all the information from the sensors and publish a REST service to the server with it (Link(4)). Additionally, it creates pipes to send the video and audio information to the server (Link(5,6)).

For this section, Java is employed and Netbeans as IDE.  

#Hardware configuration

The navigation of the PI-oneer is performed by two engines connected to two H-bridges respectively and a free roller wheel. The physic connection to control the two H-bridges from the raspberry pinout is as follows: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/gpioconnectionscheme.png)

We added an advisory led to indicate when the application is working and listenning the server orders. If the led is toggling, then the Java Client application is running successfully and ready to go. 

Both, the server and the client are operational automatically with the boot of the raspberry. 




