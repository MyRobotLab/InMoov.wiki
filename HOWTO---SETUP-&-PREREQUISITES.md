[SETUP & PREREQUISITES]  
[SOON STABLE RELEASE & OFFICIAL DOC]

* **FIRST TIME INSTALLATION**  
* **UPDATE**  

***
**FIRST TIME INSTALLATION** 

***

1/ Download  
_JAVA_ - https://www.java.com/fr/download/manual.jsp  
( if your computer is 64bit, please take 64bit version )  
_CHROME_- https://www.google.fr/chrome/browser/desktop/index.html ( set it default )  
_ARDUINO_- https://www.arduino.cc/en/Main/Software  
_KINECT SDK_ ( if you have one , it is important you do it now ) - https://www.microsoft.com/en-us/download/details.aspx?id=40278  
2/ Set the Port com of your Arduino(s) in device manager to 115200 BAUD.  
3/ Create a new folder **mrl** on root of your disk ( no spaces !! )    
4/ Download myrobotlab.jar beta : http://34.201.4.170/deploy/develop/myrobotlab.jar  
5/ Download the launcher : ( right click, save as ) : https://raw.githubusercontent.com/MyRobotLab/inmoov/develop/START_INMOOV.bat  
( linux / macOs - don't forget chmod 777 ./start_inmoov.sh : https://raw.githubusercontent.com/MyRobotLab/inmoov/develop/start_inmoov.sh )  
![](http://myai.cloud/pic/mrlsetup.png)  
6/ Click START_INMOOV.bat and wait until Inmoov said "Hello".  
7/ Close MRL and put MRLcomm.ino in your arduino from C:\MRL\resource\Arduino\MRLComm  
  
8/ You can setup your language,voice by editing **inmoov.config** in **InMoov/Config** folder  
9/ You can setup arduino port , by editing **service_6_Arduino.config**


***
 
**UPDATE**  

***
Just replace the jar by a new one ( step 4 ) 
Maybe the software will ask you to update mrlcomm
