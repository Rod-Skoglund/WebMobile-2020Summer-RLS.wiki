# **Mobile-Lesson6 (ICP13)**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson6 focuses on speech to text and text to speech functionality. The goal is to develop an application that will ask your name and respond to a specific set of requests. 

___
# SpeechToText Application
## Design:
I started with the starter code which has a lot of the interaction. I added code in the Main Activity and Manifest file to add the requested functionality. Unfortunately I was not able to get it to work. I worked with my teammates and the code should be good, ut it does not work. I am apparently missing a configuration on my phone. It does respond to the selection of the microphone and asks for input (speech). It will then display what you said.

## Screenshots of the working SQLite application.
The following screenshots show the a step by step process of adding this application. 

### Main Screen
This screen shows the title screen that shows the title and microphone button for the application. 

> ![Main Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson6/images/1-MainPage.png)

### Google Input Screen
This screen shows the result of selecting the microphone button. Google is asking for you to speak so it can take that as your input.

> ![Google Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson6/images/2-GoogleSpeechScreen.png)

### Result of saying something to the Google Screen
This screen shows the results after speaking to the Google screen.

> ![Response Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson6/images/3-SpeechToTextScreen.png)

___

## Code Samples

### AndroidManifest.xml Code
The following screen shot shows the code from the AndroidManifest.xml file. In an attempt to get it to work, I added some permissions - it did not work.
> ![AndroidManifest.xml](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson6/images/4-code-AndroidManifest.png)

### MainActivity.java Code
This screen show the code from the MainActivity.java. This includes the coding changes which should work, but it is not. Expect a configuration or permission problem.
> ![MainActivity.java](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson6/images/5-code-MainActivityChanges.png)

___
