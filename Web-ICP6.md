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
The following screenshots show the inital home screen, the initial search screen and the populated search screen. 

> ![Initial Home Screen]()

> ![Initial Search Screen]()

> ![Populated Search Screen]()

## Coding Screenshots
The following shows the key sections of code that make this application work (added by me). Note: The starter code was not pointing to the data as needed in the EDAMAM (recipe) display. It needed to be changed from "recipe." to "recipe.recipe.".

> ![FourSquare API call]()

> ![EDAMAM API Call]()

> ![Corrections to displayed data]()

___
***************************************************************************************************************
### In Class Programming (ICP):
# 1. Hover Image task 
This task is to develop a page (some of which was provided by the startup code) with a larger, blank image and three smaller images on the page. When the user moves the mouse over one of the three smaller images, the image is displayed in the larger blank image with the alt text from the smaller image displayed on the larger page as well. When the mouse is moved off the page, the original screen and all the original images are returned to their areas. The first screen shot below is the initial screen image. The second shows what happens when you move the mouse over one of the three smaller images.


> ![Hover Task Initial Page](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/HoverImage-Initial.png)

> ![Hover Task MouseOver Page](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/HoverImage-MouseOver.png)

The HTML code that is driving this application is shown below.

> ![Hover Task Code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/HoverImage-Code.png)

# 2. GitHub User finder task
This task is to build a application that will take in a user entered name and search for the first match in the GitHub API User search. If the application finds one, it will display the login name, their avatar and the link to their GitHub main page. The following three images show the initial screen, what happens when it is able to find one or more users that match the user's input and a screen shot that shows what it looks like when it does not find a match

> ![GH User Finder Initial](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/GHUserFinder-Initial.png)

> ![GH User Finder Success Code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/GHUserFinder-Angular.png)

> ![Hover Task Code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/GHUserFinder-Error.png)

Here is the code driving the above screenshots.

> ![Hover Task Code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/GHUserFinder-Code1.png)

> ![Hover Task Code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson4/Web_Lesson4/images/GHUserFinder-Code2.png)

