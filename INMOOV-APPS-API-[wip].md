todo todo todo
...


***
**[event] ACTION IF OPENCV DETECT A FACE**
***
file : facedetected.event  
Any code you want


***
**[event] ACTION JUST BEFORE ROBOT GO TO SLEEP**  
***
file : sleep_mode.event  
Any code you want

***
**[event] ACTION JUST AFTER ROBOT WAKE UP**
***  
file : wakup_mode.event  
Any code you want

***
**NEOPIXEL ACTION**
***
`PlayNeopixelAnimation("Animation Name", red, green, blue, speed)`  
	
`#Animations;`  
	`#"Color Wipe"`  
	`#"Larson Scanner"`  
	`#"Theater Chase"`  
	`#"Theater Chase Rainbow"`  
	`#"Rainbow"`  
	`#"Rainbow Cycle"`  
	`#"Flash Random"`  
	`#"Ironman"`  

	`#speed: 1-65535   1=full speed, 2=2x slower than 1, 10=10x slower than 1`

	
***
**VOCAL INTERRACTION** 
***
**ear interpretation**  

file : myapp_language.ear  

`ear.addCommand("VOCAL COMMAND", "python", "PYTHON_FUNCTION")`  
`ear.addCommand("VOCAL COMMAND", "python", "PYTHON_FUNCTION")`  

**text to speech**  

`talk("SOMETHING")` > robot speak and immediately go next action  
`talkBlocking("SOMETHING")` > wait until robot finished speaking  




