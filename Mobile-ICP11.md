# **Mobile-Lesson4 (ICP11)**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson4 allows you to learn how to access the different components of the Android system such as the camera, location, and sensors. These can be incorporated in any apps to add more features in addition to apps that are built entirely on these components.

## Design:
I started with the starter code which has a lot of the interaction. I added code for the Locate Me and Storage functionality, but the code that was provided as part of the starter code already addressed the Camera and Audio functionality (Audio worked out of the box for others, but I am missing a key configuration for it to work). After working hard to get things to work on Genymotion, I elected to go with the recommended Vysor Mirroring application to test the code/system.

## Screenshots of the working application.
The following screenshots show the a step by step process of adding this application. 

### Main Screen
This screen shows the title screen with the options available for the application. This is provided by the starter code. 

> ![Main Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/MainPage.png)

### Locate Me Screen
This screen shows the Locate Me screen. It has successfully found me using the GPS info from my phone.

> ![Locate Me](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/LocateMe.png)

### Take Photo Screen
This screen shows the Take Photo screen. It shows the results of going through the sequence of activating my Camera, taking the picture and putting the picture on this page. 

> ![Take Photo](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/TakePhoto.png)

### Storage Screen
This screen shows the results of typing in some text, hitting the save button then hitting the open button which shows what was entered, but is reading the info from the phone storage. 

> ![Storage](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/Storage.png)

### Audio Screen
This screen shows main Audio screen. Unfortunately, I was not able to get this to work. I am assuming I am missing a configuration setting to make this work.  

> ![Audio](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/Audio1.png)

### Audio Error Screen
This screen shows the error I receive when I stop the recording an attempt to listen to the recording. 

> ![Audio Error](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/AudioError.png)

___

## Code Samples

### AndroidManifest Code
The following screen shot shows the code entered to allow the application to access the internet and provide an additional location permission for use by the Locate Me activity.
> ![AndroidManifest.xml](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/CodeAndroidManifest.png)

### LocationActivity Code
This screen show the code from the LocationActivity.jave file which provides the Locate Me functionality to the application.
> ![LocationActivity.java TODO 4](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/CodeLocateMe.png)

### StorageActivity Code
This screen show the code from the StorageActivity.java file provides the Storage functionality to the application.
> ![LocationActivity.java TODO 4](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson4/images/CodeStorage.png)
___
