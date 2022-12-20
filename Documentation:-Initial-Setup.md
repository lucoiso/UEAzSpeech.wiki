## Installation (Github)
Clone this repository or download the .zip file in the latest version from [Release page](https://github.com/lucoiso/UEAzSpeech/releases) and drop the files inside the 'Plugins/' folder of your project folder.
Note that if your project doesn't have a 'Plugins' folder, you can create one.

## Installation (Unreal Marketplace)
Download and install the plugin directly from [Unreal Marketplace](https://www.unrealengine.com/marketplace/en-US/product/azspeech-async-text-to-voice-and-voice-to-text).

## Setup
![19201080_2](https://user-images.githubusercontent.com/77353979/208755889-c13c55ae-41aa-4f9b-96e0-e2638a254e66.png)

Fill the settings with your Microsoft Azure credentials and default parameters.

## C++ only
**You need to include the module "AzSpeech" as dependency inside your .Build.cs class to be allowed to call AzSpeech functions from C++.**

To use a task, you'll need to include the specific header:
* Speech to Text: _#include "AzSpeech/Tasks/SpeechToTextAsync.h"_  
* .wav File to Text: _#include "AzSpeech/Tasks/WavFileToTextAsync.h"_  
* Text to Speech: _#include "AzSpeech/Tasks/TextToSpeechAsync.h"_  
* Text to .wav File: _#include "AzSpeech/Tasks/TextToWavFileAsync.h"_  
* Text to Audio Data: _#include "AzSpeech/Tasks/TextToAudioDataAsync.h"_  
* Text to Sound Wave: _#include "AzSpeech/Tasks/TextToSoundWaveAsync.h"_  
* SSML to Speech: _#include "AzSpeech/Tasks/SSMLToSpeechAsync.h"_  
* SSML to .wav File: _#include "AzSpeech/Tasks/SSMLToWavFileAsync.h"_  
* SSML to Audio Data: _#include "AzSpeech/Tasks/SSMLToAudioDataAsync.h"_  
* SSML to Sound Wave: _#include "AzSpeech/Tasks/SSMLToSoundWaveAsync.h"_  

Note: In C++, the class name is similar to the include and the task creation function is the class name minus the "Async". For example:
1. Using Speech to Text:  
a. Class name: _SpeechToTextAsync_  
b. Function name: _SpeechToText_  
c. Call: _SpeechToTextAsync::SpeechToText(PARAMS...);_

2. Using .wav File to Text:  
a. Class name: _WavFileToTextAsync_  
b. Function name: _WavFileToText_  
c. Call: _WavFileToTextAsync::WavFileToText(PARAMS...);_