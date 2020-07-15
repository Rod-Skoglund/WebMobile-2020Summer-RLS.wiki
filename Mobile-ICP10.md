# **Mobile-Lesson3 (ICP10)**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson3 helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

## Design:
I started with the starter code which has a lot of the interaction. There are 5 TODOs in the code. !-3 are in the QueryUtil.java file. TODO 4 is in the EarthquakeActivity.java file and the last one, TODO 5, is in the AndroidManifest.xml file. I completed the code as shown below to address this missing functionality.  

## Screenshots of the working application.
The following screenshots show the a step by step process of adding this application. 

### Initial Screen
This screen shows the list of earthquakes (or a subset of them). Each item in the list is a link to bring up the USGS information about that specific event. That is shown in the second screenshot below. To return to the main page, you need to select the back-button. The application is running in GenyMotion. 

> ![Initial Home Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson3/Mobile_Lesson3/images/EarthquakeApp-page1.png)

### Earthquake Event Info from USGS
> ![List of Earthquakes](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson3/Mobile_Lesson3/images/EarthquakeApp-page2.png)


## Code Samples

### TODO Code
This screen show the code from the QueryUtils.jave file and addresses TODOs 1-3. TODO 1 creates a URL from the info that was passed into the function (requestUrl) and makes a GET request to it. TODO 2 reads from the URL created above and stores the info into a string. TODO 3 parses the info from #2 above and puts it into a JSON object. It extracts specific values and creates earthquake objects with this data. It writes them to a list and returns the list.
> ![QueryUtils.java TODO 1-3](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson3/Mobile_Lesson3/images/TODO-1-2-3.png)

This screen show the code from the EarthquackActivity.jave file and addresses TODOs 4. This TODO creates and starts an intent to bring up the info from the USGS site.
> ![EarthquackActivity.java TODO 4](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson3/Mobile_Lesson3/images/TODO-4.png)

This screen show the code from the AndroidManifest.xml file and addresses TODOs 5. This is to allow he app to connect to the internet.
> ![AndroidManifest.xml TODO 5](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson3/Mobile_Lesson3/images/TODO-5.png)
___
