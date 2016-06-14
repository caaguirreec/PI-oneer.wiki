#Welcome to the PI-oneer wiki!
This project is designed to explore and monitor spaces with a beautiful and autonomous robot-car employing a raspberry pi2 and raspberry pi3 as brain. The architecture is based on a server-client basis and a REST transference using wifi network. Initially, server and client are located in the raspberry, however, the server can be easily moved to a more powerfull device when the computational cost of the autonomous thinking increases.

#Tools 
##Server 
Javascript and NodeJS as server is the choice of us, as developers, just because it looked fun, and indeed, it is!. Also, it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/structure.png)

##Client
For this section, Java is employed. The client listens the server through an active REST service and according to changes in it, controls the output(engines, and other things), allowing a remote control from the user through a web page. (Stage 1)
We use Netbeans as IDE.  

The basic physic connection which allows to test is: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/gitimages/gpioconnectionscheme.png)

The advisory led is used to know without an HDMI connection if the application is working and listenning the server orders. If the led is toggling, then the Java Client application is running successfully and ready to go. 

Both, the server and the client are operational automatically with the boot of the raspberry. 




