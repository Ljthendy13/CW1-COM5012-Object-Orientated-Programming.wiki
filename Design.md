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
## Non-Functional Requirements
* All Stored Information Will Be Stored Securely
* Some Information (Such As Passwords) Is Available Only To System, Whereas Other Information (Such As User Action And Request History) Should Be Available to Some Users With Specific Levels Of Clearance
* System Should Function Quickly
* System Should Always Follow All Rules Defined For It

# Class Diagram
![temp start of class diagram](https://github.com/Ljthendy13/CW1-COM5012-Object-Orientated-Programming/blob/main/ClassDiagramVersion4.png)