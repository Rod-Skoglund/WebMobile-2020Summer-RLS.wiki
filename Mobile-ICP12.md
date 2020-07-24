# **Mobile-Lesson5 (ICP12)**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson5 focuses on Android Database applications. It woks with two types of database applications: (1) SQLite and (2) Firebase. SQLite is  local DB on the device, Firebase is a cloud based db that is accessible by multiple devices using the same db. This ICP is split into the two DB Applications as shown below.

#SQLite Application
## Design:
I started with the starter code which has a lot of the interaction. I added code in the Employee Activity and XML files to add the Update and Delete functionality for the Employee info.

## Screenshots of the working SQLite application.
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
