# **Mobile-Lesson1**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Mobile_Lesson1 the installation and use of Android Studio to create a simple login page. <br>

## Design:
I started with the starter code but it was missing key elements such as several directories and the critical "AndroidManifest.xml" file. After fighting to get it to work, I talked to my teammates and started a new application. The general design was to start on a Login Screen with a title, user name and password entry fields along with a Submit button to process teh login. It will accept only one login (username = admin, Password = admin). Not other login will work. When the user logins in with the admin account, they will be moved to a new page that displays "Welcome" and provides a logout button. The logout button will send you back to the login page.

## Screenshots of the working application.
The application works on my personal phone, but I do not have an emulator working yet, so I do not have actual screenshots of it working. The following images show the Initial Login Page as well as the Welcome page which is where you go when you successfully login (with the admin/admin account and password.

### Initial Login Screen
This screen shows the initial login screen with three books that exist in the DB.
> ![Initial Login Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Mobile/Mobile_Lesson1/images/LoginPage.png)

*************************************************************

### Initial Database
This shows the initial contents of the database. Not that there are  total of three documents which agrees with the initial page above.
> ![Initial DB](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/InitialDB.png)

### Book Details
This shows the the details of one of the books
> ![Book Details](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/BookDetails.png)

### Creating Book
This shows the how a book is created
> ![Book Details](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/CreatingBook.png)

### Main with Added Book
This shows the main page with the added book.
> ![Main with added book](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/MainPageAddedBook.png)

### Updated Database
This shows that the new book was added to the databaase. Note there are now 4 documents in teh database
> ![Updated DB](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/DB-4Docs.png)

### Edit a Book
This shows how a book can be edited
> ![Edit a Book](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/EditingBook.png)

### Main with Updated Book
This shows the main page with the updated book.
> ![Main with updated book](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/MainChangedBook.png)

### Main with deleted book
This shows the main page with the updated book.
> ![Main with deleted book](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/MainAfterDelete.png)

## Code Samples

### Book Schema
This shows the Book Schema definition.
> ![Book Schema](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-Schema.png)

### book.js - Update and Delete functions
This shows the added code for the Update and Delete functionality.
> ![book.js Update - Delete](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-bookjs-Update-Delete.png)

### Book Details code
This shows the added code for the buttons on the Book Details page
> ![Book Details - button code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-BookDetailComp.png)

### Edit and Details Buttons
This shows the code for the Edit and Delete buttons
> ![Book Details - button code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-UpdateBookButtons.png)

### Book Details code
This following two screenshots show the Book Edit Component code.
> ![Book Details - button code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-BookEditComp-1.png)

> ![Book Details - button code](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/Code-BookEditComp-2.png)

___
