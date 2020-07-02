# **Web-Lesson7**

## Web and Mobile Programming (CSEE-5590) course at the University of Missouri - Kansas City (UMKC)
### Author: Rod Skoglund

___

### In Class Programming (ICP):
The Web_Lesson7 sub-folder focuses on learning how to program in a MEAN environment. The task is to complete a Library Management System. We need to add the connection to a MongoDB and complete the code to implement the Edit Book and Delete Book functionality. <br>

## Design:
I started with the starter code which provides the main display (shows all the books in the system), the Adding a Book functionality, but does not connect to a MongoDB. It does provide some DB code, but not the connection. I created a local DB, installed MongoDB Compass and was able to view my DB via Compass.I used the Book-Edit component to manage the Edit a Book functionality. I added code to  initialize the display and populate it with the Book that is associated with the MongoDB ID (primary key). I added the On Submit functionality that uses the api.updateBook function. After it completes the update, it will display the Book Details page. I created a Book-Delete component only to find that there was a much easier way to perform this operation. I added a direct call to the api.deleteBook method. After deleting the book it will display the main page with the list of books (note that the book was deleted). You can see the changes to the MongoDB by refreshing Compass and you see the list of documents adjusted appropriately. 

## Screenshots of the working application.
The following screenshots show the a step by step process of adding this application. 

### Initial Screen
This screen shows the initial screen with three books that exist in the DB.
> ![Initial Home Screen](https://github.com/Rod-Skoglund/WebMobile-2020Summer-RLS/blob/master/2020Summer-Web/Web_Lesson7/LibraryManagementSystem/images/InitialScreen.png)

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
