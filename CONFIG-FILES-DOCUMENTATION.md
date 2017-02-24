In the script all personnal parameters are stored into config files.  
Personnal parameter is , exemple : servo map, arduino ports, language etc...  
At first start, config files have a .default extension and are renamed to .config, only if a .config doesn't exist.  
It is usefull to easy update the whole script anytime, without lost personnal paramètres.  


*** Technical description ***  

**ScriptType** > Arduino configuration  
; RightSide: Also called FINGERSTARTER : connect one arduino ( called right ) to use FingerStarter + inmoov right side  
; LeftSide: connect one arduino ( called left) to use head / inmoov left side  
; NoArduino: vocal Only / not implemented yet  
; Full: Both side arduinos connected  

**MyvoiceTTS** > text to speech engine  
MarySpeech or NaturalReaderSpeech  

**MyvoiceType** > Name of the tts voice  
; Voices are automatic donwloaded  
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
;ear.addCommand : it's is hardcoded text, very simple to use and script  
;chatbot : Very powefull AIML engine  

**EarEngine**=WebkitSpeechRecognition  
;WebkitSpeechRecognition or Sphinx  

**IsMute**=0 ( don’t speak about robot startup routine )  
[GENERAL]  
**LoadingPicture** >   myrobotlab logo at startup   
True / False  
**StartupSound** >  custom sound at startup  
True / False  
**IuseLinux** >  some tweaks if u use linux based system or mac  
True / False  
**LaunchSwingGui** > chose if SwingGui open up, you can disable it to speedup, maybe ?  
True / False  
;----------------------------- SKELETON CONFIGURATION ----------------------------------------  
