# Requirements Capture
## Functional Requirements (Identification)
### All Users
* Log In To Existing Personal Account
* Change Their Password
* View All Books
### Members
* Register A New Account
* View Personal Borrowing Information
* Search For Books By Title
* Search For Books By Author
* Borrow Books (Up to 5 Per User Before Any Rule Alterations)
* Return Books
* Request To Reserve Books That Are Currently Unavailable
### Librarians
* Add Books
* Update Books
* Remove Books
* Receive Reservation Requests
* Generate Reports Of Overdue Books
* Print Reports
### Administrators
* Manage Accounts Of Members
* Manage Accounts Of Librarians
* Set Rules
* Edit Rules
* Remove Rules
### System
* Store Login Information
* Send Alerts To Users For Book Return Due Dates
* Send Alerts To Users For Overdue Books
* Send Alerts To Users When Reserved Books Become Available
### Requests
* Store Type Of Request
* Store User Making Request
* Store Related Book
### Rules
* Store Rule Description
* Store Related Values
## Functional Requirements (Descriptions)
| Requirement | Description |
| ------------- | ------------- |
| Log In | All users of the system should be able to log into an account using a username and password. This account should be unique to this user and it's password kept private from all other users. |
| Change Their Password | All users of the system should be able to update their account's password to a new value. |
| View All Books | All users of the system should be able to view a list of all books available on the system. |
| Register A New Account | Users without an account should be able to create a new member account from the main menu. |
| View Personal Borrowing Information | Members should be able to view information about all the books currently borrowed by them. |
| Search For Books By Title | Members should be able to search the system for books using their title. |
| Search For Books By Author | Members should be able to search the system for books using their author. |
| Borrow Books | Members should be able to borrow books from the system, so long as they have not already borrowed above a set limit or have an overdue book. |
| Return Books | Members should be able to return books that they have borrowed to the system. |
| Request To Reserve Books That Are Currently Unavailable | Members should be able to create a request on an unavailable book to borrow it upon it's return. |
| Add Books | Librarians should be able to add new books to the system with a title and author. |
| Update Books | Librarians should be able to update the title or author of existing books in the system. |
| Remove Books | Librarians should be able to remove books from the system. |
| Receive Reservation Requests | Librarians should be able to view and handle reservation requests made by members. |
| Generate Reports Of Overdue Books | Librarians should be able to generate a report of overdue books at the time of generation. |
| Print Reports | Librarians should be able to print generated reports. |
| Manage Accounts Of Members | Administrators should be able to view and remove member accounts. |
| Manage Accounts Of Librarians | Administrators should be able to view and remove librarian accounts, as well as creating new ones. |
| Set Rules | Administrators should be able to create new rules for the system along with any required information. |
| Edit Rules | Administrators should be able to edit the descriptions of any rules in the system along with any values associated with them. |
| Remove Rules | Administrators should be able to remove rules from the system. |
| Store Login Information | Login information for all users should be securely stored in the system. |
| Send Alerts To Users For Book Return Due Dates | Alerts should be sent to members on login reminding them of borrowed book's due dates. |
| Send Alerts To Users For Overdue Books | Alerts should be sent to members on login reminding them of any overdue books, and that they are unable to borrow until overdue books are returned. |
| Send Alerts To Users When Reserved Books Become Available | Alerts should be sent to members on login when a book they made a reservation request for has become available and been borrowed by their account. |
## Non-Functional Requirements
* All Stored Information Will Be Stored Securely
* Some Information (Such As Passwords) Is Available Only To System, Whereas Other Information (Such As User Action And Request History) Should Be Available to Some Users With Specific Levels Of Clearance
* System Should Function Quickly
* System Should Always Follow All Rules Defined For It

# Class Diagram
![temp start of class diagram](https://github.com/Ljthendy13/CW1-COM5012-Object-Orientated-Programming/blob/main/ClassDiagramVersion4.png)