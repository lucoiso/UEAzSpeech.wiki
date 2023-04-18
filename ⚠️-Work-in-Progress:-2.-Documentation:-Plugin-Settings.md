![image](https://user-images.githubusercontent.com/77353979/232863420-688f4bb1-d6d2-4b13-b2d1-becde9d12e99.png)

## Default Options

These values will be used as default values of the tasks. They will be used by tasks with "... with Default Options" in their names and by structures without respective values set.

Note that Subscription Options are obligatory to contain values, or some tasks won't work as expected, mainly editor tools.

## Default Options: Subscription Options:
* Subscription Key is the Key 1 or 2 found in Azure Portal.

## Thread
These options are related to how the generated threads behaves.

## Information
Except the Viseme property, all properties are useful for debugging. The 'Filter Viseme Facial Expression' option will remove all viseme data that doesn't contains the Animation property from SSML based synthesis tasks w/ viseme.

## Extras
* **Phrase List Map**: Phrase List groups to use in recognition tasks. ([Microsoft Documentation: Phrase List](https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service/improve-accuracy-phrase-list?tabs=terminal&pivots=programming-language-cpp))  
* **String Delimiters**: These delimiters are used by the Check Result From Recognition Map function to separate words in a phrase.  
* **Recognition Map**: A helper map to check recognition values with a match map in Check Result From Recognition Map function  