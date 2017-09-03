*** Technical description ***  
*** TODO NEED SOME UPDATES ***

In the script all personal parameters are stored into config files.  
Personal parameter is , example : servo map, arduino ports, language etc...  
At first start, config files have a .default extension and are renamed to .config, only if a .config doesn't exist.  
It is useful to easy update the whole script anytime, without lost personal parameters.  

;----------------------------- MAIN CONFIGURATION ----------------------------------------  
Inside main folder  

**ScriptType** > Arduino configuration  
; RightSide: Also called FINGERSTARTER : connect one arduino ( called right ) to use FingerStarter + inmoov right side  
; LeftSide: connect one arduino ( called left) to use head / inmoov left side  
; NoArduino: vocal Only, useful to test chatbot 
; Full: Both side arduinos connected  

**MyvoiceTTS** > text to speech engine  
MarySpeech or NaturalReaderSpeech  

**MyvoiceType** > Name of the tts voice  
; Voices are automatic downloaded  
; MaryTTS voices - take HSMM ones - http://myrobotlab.org/content/marytts-multi-language-support  
; NaturalReaderSpeech voices : https://www.naturalreaders.com/voicelist.html  

**MyLanguage**> Language of ear,mouth and chatbot folder  
; en,fr,de,it  

[**ARDUINO**]  
MyRightPort=COMX  
MyLeftPort=COMX  

**ForceArduinoIsConnected** >  bypass arduino verification   
True / False  

[VOCAL]  
**EarInterpretEngine**=ear.AddCommand   
;ear.addCommand : it is hardcoded text, very simple to use and script  
;chatbot : Very powefull AIML engine  

**EarEngine** >  WebkitSpeechRecognition or Sphinx  
**IsMute** ( don’t speak about robot startup routine )  
True / False  
**LoadingPicture** >   myrobotlab logo at startup   
True / False  
**StartupSound** >  custom sound at startup  
True / False  
**IuseLinux** >  some tweaks if you use linux based system or mac  
True / False  
**LaunchSwingGui** > chose if SwingGui open up, you can disable it to speedup, maybe ?  
True / False  

;----------------------------- SKELETON CONFIGURATION ----------------------------------------  
Inside inmoovSkeleton folder  

**[SERVO_MINIMUM_MAP_OUTPUT]** > your servos minimal limits    
**[SERVO_MAXIMUM_MAP_OUTPUT]** > your servos maximal limits  
**[SERVO_REST_POSITION]** > the position your want the servo take when you call a servo.rest()  
**[MOUTHCONTROL]** > activate a software jaw moving while robot speaking  
**[AUDIOSIGNALPROCESSING]** > realtime jaw moving based on signal audio  
**[SERVO_INVERTED]** > you can invert a servo here  
**[MINIMUM_MAP_INPUT]** > used to tweak the map calculation  
**[MAX_VELOCITY]** > The maximum speed your servo can move without breaking anything
**[SERVO_PIN]** > force a non standard Inmoov pin  

;----------------------------- SERVICES CONFIGURATION ----------------------------------------  
Inside services folder  

**NeoPixel.config** :  

**isNeopixelActivated** > functionality activation  
True/False  
**NeopixelMaster** > On witch arduino RX/TX is connected ?    
left/right  
**NeopixelMasterPort** > On witch port RX/TX is connected ? 
COMx for usb / Serialx for rx-tx ( Serial is case sensitive )
**pin** > On witch pin neopixel is connected ?  

**NervoBoardRelay.config** :  
Useful to control power of your nervoboard with relay

**PIR.config** :  
Human presence detector  
`[MAIN]`  
`isPirActivated=True`  

`;witch arduino control pir :` 
`PirControlerArduino=right`  
`PirPin=23`  
`PlayCurstomSoundIfDetection=True`  

`[TWEAK]`  
`;5 minutes after presence detected`  
`HumanPresenceTimeout=300000`  

;----------------------------- INMOOV LIFE and AUTOMATION ----------------------------------------    
Inside InmoovLife folder --> wip (work in progress)  

[**AUTOLISTEN**] > auto restart chrome red button  
Activated  
True/False  
TimerValue=15000  

[**HEALTHCHECK**]  > wip robot health check  
Activated=True  
TimerValue=60000  

[**MOVEHEADRANDOM**] > random move the head while speaking  
RobotCanMoveHeadWhileSpeaking=True

