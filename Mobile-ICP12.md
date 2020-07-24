# **Mobile-Lesson5 (ICP12)**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson5 focuses on Android Database solutions. It works with two types of database applications: (1) SQLite and (2) Firebase. SQLite is  local DB on the device, Firebase is a cloud based db that is accessible by multiple devices using the same db. This ICP is split into the two DB Applications as shown below.

___
# SQLite Application
## Design:
I started with the starter code which has a lot of the interaction. I added code in the Employee Activity and XML files to add the Update and Delete functionality for the Employee info.

## Screenshots of the working SQLite application.
The following screenshots show the a step by step process of adding this application. 

### Main Screen
This screen shows the title screen with the options available for the application. This is provided by the starter code. 

> ![Main Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/mainScreen.png)

### Employer Screen
This screen shows the main Employer screen.

> ![Employer Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/EmployerScreen.png/)

### Employer Search Screen
This screen shows the results of selecting the search button on the Employer screen. It shows the list of employers at the bottom of the screen.

> ![Employer Search Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/searchScreen.png)

### Employee Screen
This screen shows the main Employee screen. It shows teh two additional buttons to perform the Update and Delete functionality.

> ![Employee Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/EmployeeScreen.png)

### Employee Search
This screen shows the results of selecting the Search button. It shows the different Employees in the system and their details.  

> ![Employee Search](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/EmployeeSearch.png)

### Employee Update
This screen shows the results of making a change to an employee record. Notice that the position changed from Cook to Pilot and the employer changed from test to Amazon.

> ![Employee Update](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/EmployeeUpdate.png)

### Employee Delete
This screen shows the results of selecting the Delete button. The search button was selected and you see that the "w1" employee is no longer listed. 

> ![Employee Delete](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/EmployeeDelete.png)

___

## SQLite Code Samples

### activity_employee.xml Code
The following screen shot shows the code activity_employee.xml file. This shows the addition of the Update and Delete buttons.
> ![activity_employee.xml](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/code-activity_employee-xml.png)

### strings.xml Code
This screen show the code from the strings.xml. This shows the addition of the Update and Delete strings.
> ![strings.xml](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/code-strings-xml.png)

### EmployeeActivity.java - Update Code
These two screens show the code from the EmployeeActivity.java - Update functionality (too large for a single screen).
> ![EmployeeActivity.java Update-1](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/code-EmployeeActivity-UpdateDB1.png)

> ![EmployeeActivity.java Update-2](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/code-EmployeeActivity-UpdateDB2.png)

### EmployeeActivity.java Delete Code
This screen shows the code from the EmployeeActivity.java - Delete functionality.
> ![EmployeeActivity.java Delete](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/SQLite/images/code-EmployeeActivity-Delete.png)
___
___
# Firebase Application
## Design:
I started with the starter code which has a lot of the interaction. I added code in the Home Activity and XML files to add the Logout functionality.

## Screenshots of the working Firebase application.
The following screenshots show the a step by step process of using this application. 

### Initial Firebase Database
This screen shows the initial Firebase Database. It shows few users already in the system. 

> ![Initial Firebase Database](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/initDB.png)

### Main Screen
This screen shows the title screen with the options available for the application. This is provided by the starter code. 

> ![Main Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/mainScreen.png)

### Create Account
This screen shows the screen to create a new account. It shows the entry of a new account.

> ![Employer Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/CreateAccount.png)

### Main SignIn Screen
After creating the new account, you are sent to the login screen. This shows the empty screen waiting for a user to login.

> ![Employer Search Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/SignIn.png)

### Signing in with the new account
This shows that we can login with the new account we created above.

> ![Employee Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/SignIn2.png)

### Logged in to the system
After logging in, it goes to a page where you can add more information about the user.  

> ![Employee Search](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/SignedIn.png)

### Updated Firebase Database
This shows the Firebase Database after we created the new account. You can see that the new account is included in the Database.

> ![Employee Update](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/UpdatedDB.png)

___

## Firebase Code Samples

### google-services.json Code
The following screen shot shows the code google-services.json file. This shows teh connection to my Firebase Database.
> ![google-services.json](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/code-google-services-json.png)

### HomeActivity.java Code
This screen show the code from the HomeActivity.java Signout functionality.
> ![HomeActivity.java](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/code-HomeActivity-java.png)

### activity_home.xml Delete Code
This screen shows the code from the activity_home.xml. It shows the addition of the Signout button.
> ![activity_home.xml](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson5/Firebase/images/code-activity_home-xml.png)
___
