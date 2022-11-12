# Recognizers

Recognizers tasks will convert a determined audio into a text. It could be either speech or a .wav file.  
* These tasks currently support single recognition and continuous recognition by checking a boolean parameter to activate or not the continuous task work.  
* In the LanguageID value box, you can let as "Default" to use the default language from Project Settings -> AzSpeech or "Auto" to use the Language Indentification feature from Azure SDK.  
* Each task will return the final recognized text as FString but you can also use the 'Async Task' output to call other functions such as Stop AzSpeech Task (only works on continuous tasks) and some helpers to get the values before the task ends.  

There are currently two tasks performing recognition in this plugin:

## Speech to Text:  
![image](https://user-images.githubusercontent.com/77353979/201474091-fc8cb7f6-e8aa-4255-ae5a-e5c0f407df85.png)

```
C++ Include: #include "AzSpeech/Tasks/SpeechToTextAsync.h"
```

## .wav File to Text:  
![image](https://user-images.githubusercontent.com/77353979/201474132-36a17412-3d2c-4131-ac14-7f4bde5decdb.png)

```
C++ Include: #include "AzSpeech/Tasks/WavFileToTextAsync.h"
```

# Synthesizers

_Work in Progress - Updating the new Documentation..._