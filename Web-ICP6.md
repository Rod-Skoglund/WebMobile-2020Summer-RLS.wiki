# **Web-Lesson6**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Web_Lesson6 sub-folder focuses on learning routers, services, HTTP and RESTful APIs in Angular. It is broken down into two sections; 
1. Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)
2. Create an application in Angular which displays recipes (Hint: Use EDAMAM API). <br>

If possible, combine both the APIs in a single application. 
(Given starter code has both together. Change the UI if you are going to use this code) 

## Design:
I started with the starter code which covers both 1 and 2 above, but is missing key information and code to make it work. I obtained API keys for both FourSquare and EDAMAM websites. These keys are required to request and get info from those websites. With the help from one of my teammates, I was able to get the call to both the websites and pull the information back so I could display it on the page. 

## UI Changes:
I changed the background, text color for both the Home and Search routes. I also changed the button so you can read it and to give it more style (bootstrap based changes). I changed the column headers so they are more attractive and give a little more to the look and feel of the page. Because it is using bootstrap, the website is responsive - the two columns will stack when the screen gets too small.

## Screenshots of the working application.
The following screenshots show the initial home screen, the initial search screen and the populated search screen. 

> ![Initial Home Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/initHome.png)

> ![Initial Search Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/initSearch.png)

> ![Populated Search Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/popSearch.png)

## Coding Screenshots
The following shows the key sections of code that make this application work (added by me). It shows the EDAMAM and FourSquare API calls as well as some corrections to make the Search component HTML file work correctly. Note: The starter code was not pointing to the data as needed in the EDAMAM (recipe) display. It needed to be changed from "recipe." to "recipe.recipe.". There were other minor changes to change the background, text coloring and table heading row color changes that are not shown below.

> ![FourSquare API call](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/FourSquare-API.png)

> ![EDAMAM API Call](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/EDAMAM-API.png)

> ![Corrections to displayed data](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson6/ICE-MashUp/MashUp/images/Corrections.png)

___
