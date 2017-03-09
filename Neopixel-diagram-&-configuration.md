Tu use a neopixel you need a dedicated arduino. A small one , Arduino Nano or promini is enough.
You have 2 options to connect this 3rd arduino  

- Using RX/TX pin of left or right Arduino  

Setup:  
- Using usb cable  
1: Plug Neopixel wires like this :  
![neopixel arduino](http://www.myai.cloud/neopixel_arduino.jpg)  
2: Upload MRLcomm Inside the dedicated arduino  
3: Activate Neopixel Inside services/neopixel.config  
Change pin=2 and NeopixelMaster=COM5 of course  
`[MAIN]  
isNeopixelActivated=1   
NeopixelMaster=COM5 
NeopixelMasterPort=Serial1  
;NeopixelMaster=right / left / other previously declared in arduino.py service  
[NEOPIXEL]  
pin=2  
numberOfPixel=16  `