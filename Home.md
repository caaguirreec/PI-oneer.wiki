#Welcome to the PI-oneer wiki!

#Tools
The project is designed to monitoring a beautiful and autonomous robot-car employing a raspberry pi2 and raspberry pi3 as  brain. The architecture is based in a server-client basis and a REST transference using wifi network.Both server and client are located in the raspberry, given the lovely capabilities of that SBC.  
##Server 
Javascript and NodeJS as server is the choice of us, as developers, just because it looked as fun, and indeed, it is!. Also, it is fast, efficient and easy to develop in. We use WebStorm as IDE.  

![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/server/structure.png)

##Client
For this section, Java is employed. The client listens the server through an active REST service and according to changes in it, controls the output(engines, and other things), allowing a remote control from the user through a web page. (Stage 1)
We use Netbeans as IDE.  

The basic physic connection which allows to test is: 
![alt tag](https://github.com/caaguirreec/PI-oneer/blob/master/client%20java/RPI%20test%20connection.png)
