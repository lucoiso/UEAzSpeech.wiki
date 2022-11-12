# Recognizers

Recognizers tasks will convert a determined audio into a text. It can be either speech or a .wav file.  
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

Synthesizers tasks are responsible to convert a given text into audio. It can be either a string containing a raw text or a string containing a SSML content.
* These tasks can return an audio data container, a boolean or a USoundWave, depending on the task purpose.  
* The tasks also have the possibility to extract Viseme data (need to enable on Project Settings -> AzSpeech).  
* You can also use the 'Async Task' output to call helper functions to get some values before the task completes.  

There are currently 8 synthesizer tasks in the plugin:

## Text to Speech
![image](https://user-images.githubusercontent.com/77353979/201474742-39b04681-e3c5-474e-9f42-e6ebb86f9529.png)

```
C++ Include: #include "AzSpeech/Tasks/TextToSpeechAsync.h"
```

## Text to .wav File
![image](https://user-images.githubusercontent.com/77353979/201474790-4e6c751d-270b-44af-95c1-2e4615da0dfc.png)

```
C++ Include: #include "AzSpeech/Tasks/TextToWavFileAsync.h"
```

## Text to Audio Data
![image](https://user-images.githubusercontent.com/77353979/201474783-6ca4371f-b81c-491a-930d-de50235a90a8.png)

```
C++ Include: #include "AzSpeech/Tasks/TextToAudioDataAsync.h"
```

## Text to Sound Wave
![image](https://user-images.githubusercontent.com/77353979/201474799-b5fcc9fd-f0a3-4701-9c7f-15dda1c70fe8.png)

```
C++ Include: #include "AzSpeech/Tasks/TextToSoundWaveAsync.h"
```

## SSML to Speech
![image](https://user-images.githubusercontent.com/77353979/201474815-dc12423e-3f64-4d5e-bca1-764a2d186a30.png)

```
C++ Include: #include "AzSpeech/Tasks/SSMLToSpeechAsync.h"
```

## SSML to .wav File
![image](https://user-images.githubusercontent.com/77353979/201474820-81217106-5fb5-479e-861f-b8e068649638.png)

```
C++ Include: #include "AzSpeech/Tasks/SSMLToWavFileAsync.h"
```

## SSML to Audio Data
![image](https://user-images.githubusercontent.com/77353979/201474826-cdee6f1c-ab68-4936-bd4b-cd9a8751ef3a.png)

```
C++ Include: #include "AzSpeech/Tasks/SSMLToAudioDataAsync.h"
```

## SSML to Sound Wave
![image](https://user-images.githubusercontent.com/77353979/201474833-dee61a20-e45c-4e28-8880-6158ec367345.png)

```
C++ Include: #include "AzSpeech/Tasks/SSMLToSoundWaveAsync.h"
```

# Helper Functions Library

## Convert File to Sound Wave
![image](https://user-images.githubusercontent.com/77353979/201474954-39fefb99-0ca6-4099-86ab-d800a439ff4f.png)

Description: Runtime USoundWave importer via Audio File.

## Convert Audio Data to Sound Wave

Description: Runtime USoundWave importer via Audio Data Buffer.

## Load XML to String

Description: Load an XML file and pass its content to a string. (Useful to load SSML files)

## Qualify Path

Description: Check if the path ends with '/'.

## Qualify XML File Path

Description: Check if the file path ends with the correct extension ".xml".

## Qualify WAV File Path

Description: Check if the file path ends with the correct extension ".wav".

## Qualify File Extension

Description: Check if the file ends with the correct extension.

## Create New Directory

Description: A helper function to create a new folder.

## Open Desktop Folder Picker

Description: Open the default folder picker. (Desktop only)

## Check and Add Android Permission

Description: Check if the app has a specified permission and try adding if not. (Android only)

## Is Audio Data Valid

Description: Check if the Audio Data container is empty or not.

---

_Work in Progress - Updating the new Documentation..._