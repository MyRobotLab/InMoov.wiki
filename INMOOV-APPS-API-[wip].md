todo todo todo
...


***
ACTION IF OPENCV DETECT A FACE
***
file : facedetected.event  
Any code you want


***
ACTION JUST BEFORE ROBOT GO TO SLEEP  
***
file : sleep_mode.event  
Any code you want

***
ACTION JUST AFTER ROBOT WAKE UP
***  
file : wakup_mode.event  
Any code you want

***
VOCAL INTERRACTION  
***
**ear interpretation**  

file : myapp_language.ear  

`ear.addCommand("VOCAL COMMAND", "python", "PYTHON_FUNCTION")`  
`ear.addCommand("VOCAL COMMAND", "python", "PYTHON_FUNCTION")`  

**text to speech**  

`talk("SOMETHING")` > robot speak and immediately go next action  
`talkBlocking("SOMETHING")` > wait until robot finished speaking  




