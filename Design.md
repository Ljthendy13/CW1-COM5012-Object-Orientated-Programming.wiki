# About Capturing Requirements

Requirements Capture is the stage of development for this project I would do most differently given the opportunity to approach it again.

Originally, I captured my requirements by approaching the case study and noting the literal actions required to complete each part of each bullet point for each user type. Then I added a few more common sense requirements and moved on to the next stage.

While this produced a logical enough set of requirements to begin working on the next steps, and I could easily enough come back and alter them (as I did multiple times), I do think that with more appropriate forward planning I could have identified a better system from the beginning, which would have streamlined later stages of development much more neatly.

The main regret is that I waited until the 7th week of the module to reach out to the university's library about our own system. I created a questionnaire which can be viewed [here](https://docs.google.com/forms/d/e/1FAIpQLSeKJ678Xn9iXPAzIIdUriJCrDmKiyghFwgLDkGA6r4gx7SnEw/viewform?usp=sharing&ouid=111534629523030769271) of various questions which the Systems Librarian Natasha Minto was kind enough to answer for me.

While I was able to use these responses to streamline some of my requirements and identify gaps in my system's design, I believe that if I had reached out closer to the beginning of the project I could have made much better use of the advice I received.

Still, the advice firmly identified the most important aspects of a library system from a professional's point of view, allowing me to refine my non-functional requirements especially to fit more of a realistic interpretation of such a system.

## Example From Questionnaire

![Q&A1](https://github.com/Ljthendy13/CW1-COM5012-Object-Orientated-Programming/blob/main/Questionnaire%20Q&A%201.jpg)

# Requirements Capture
## Functional Requirements (Identification)
### All Users
1 Log In To Existing Personal Account

2 Change Their Password

3 View All Books
### Members
4 Register A New Account

5 View Personal Borrowing Information

6 Search For Books By Title

7 Search For Books By Author

8 Borrow Books (Up to 5 Per User Before Any Rule Alterations)

9 Return Books

10 Request To Reserve Books That Are Currently Unavailable

### Librarians
11 Add Books

12 Update Books

13 Remove Books

14 Receive Reservation Requests

15 Generate Reports Of Overdue Books

16 Print Reports

### Administrators
17 Manage Accounts Of Members

18 Manage Accounts Of Librarians

19 Set Rules

20 Edit Rules

21 Remove Rules

### System
22 Store Login Information

23 Send Alerts To Users For Book Return Due Dates

24 Send Alerts To Users For Overdue Books

25 Send Alerts To Users When Reserved Books Become Available

### Requests
26 Store Type Of Request

27 Store User Making Request

28 Store Related Book

### Rules
29 Store Rule Description

30 Store Related Values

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
* All Private Information Should Be Stored Securely
* System Should Function Quickly
* System Should Be Easy To Use
* System Should Follow Logical Design
* System Should Be Readable For All (Should Not Be Difficult For Colour-blind or Otherwise Differently Abled Individuals)
* System Should Always Follow All Rules Defined For It