# Pseudocode
## User Function Descriptions

````
FUNCTION GetUsername()
    RETURN username
END FUNCTION

FUNCTION SetPassword(string passIn)
    password = passIn
END FUNCTION

FUNCTION GetPassword()
    RETURN password
END FUNCTION

FUNCTION GetID()
    RETURN ID
END FUNCTION

FUNCTION GetTypeOfUser()
    RETURN typeOfUser
END FUNCTION

FUNCTION ChangePassword()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER 
END FUNCTION
````

## System Function Descriptions

````
FUNCTION Initialise()
    push preset user pointers of types MEMBER*, LIBRARIAN* and ADMINISTRATOR*, with preset usernames and passwords into listOfUsers

    push preset book pointers of types BOOK* with preset authors and titles into listOfBooks
END FUNCTION

FUNCTION Register()
    declare temporary variables STRING usernameInput, STRING passwordInput, INT id
    take username input

    DO
        FOR each USER* in listOfUsers
            IF GetUsername() == usernameInput
                output a user with this name already exists
                set usernameInput to empty
            END IF
        END FOR
    WHILE usernameInput is empty

    take passwordInput

    assign id a random number between 0 and 9999

    output usernameInput and passwordInput
    declare temporary CHAR confirmation

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input
    END WHILE

    IF confirmation == N or n
        output registration cancelled
        RETURN
    END IF

    output confirmation of creation and id

    add new user to listOfUsers

    FOR each USER* in listOfUsers
        IF GetUsername() == usernameInput
            set currentUser to user
        END IF
    END FOR
END FUNCTION

FUNCTION Login()
    declare temporary variables STRING usernameInput, STRING passwordInput, BOOL complete and INT passwordAttempts
    take usernameInput
    
    FOR each USER* in listOfUsers
        IF GetUsername() == usernameInput
            assign to currentUser
        END IF
    END FOR

    IF thisUserPointer is still empty
        output account not found
        RETURN
    END IF

    WHILE complete == FALSE AND passwordAttempts < 3
        take passwordInput
        IF currentUser GetPassword() == passwordInput
            set complete to TRUE
        ELSE
            output incorrect password
        END IF

        IF passwordAttempts == 3
            output too many attempts
            delete currentUser and assign nullptr
            RETURN
        END IF
    END WHILE

    output login completed
END FUNCTION

FUNCTION SendDueAlert()
    IF currentUser.numberOfBorrowedBooks != 0
        FOR each BOOK* in currentUser.borrowedBooks
            output title and dueDate
        END FOR
        
        declare temporary CHAR confirmation
        output confirmation request
        take confirmation
    END IF
    RETURN
END FUNCTION

FUNCTION SendOverdueAlert()
    IF currentUser.numberOfBorrowedBooks != 0
        FOR each BOOK* in currentUser.borrowedBooks
            IF dueDate < currentDate
                output title and return demand
            END IF
        END FOR
        
        declare temporary CHAR confirmation
        output confirmation request
        take confirmation
    END IF
    RETURN
END FUNCTION

FUNCTION SendReserveAlert()
    FOR each REQUEST* in listOfRequests
        IF GetRequestee() = currentUser.GetUsername()
            output title and new due date
        END IF
    END FOR
    RETURN
END FUNCTION

FUNCTION GetListOfUsers()
   RETURN listOfUsers
END FUNCTION

FUNCTION GetListOfBooks()
    RETURN listOfBooks
END FUNCTION

FUNCTION GetListOfRequests()
    RETURN listOfBooks
END FUNCTION

FUNCTION GetListOfRules()
    RETURN listOfBooks
END FUNCTION

FUNCTION ViewAllBooks()
    FOR each BOOK* in listOfBooks
        output title, author and availability
    END FOR
END FUNCTION
````

## Member Function Descriptions

````
FUNCTION GetNumberOfBorrowedBooks()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION GetBorrowedBooks()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION RequestBorrowBook()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION ViewBorrowedBooks()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION SearchForBookTitle()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION SearchForBookAuthor()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION ReturnBook()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION RequestReserveBook()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION
````

## Librarian Function Descriptions

````
FUNCTION AddBook()
    declare temporary variables STRING titleInput, STRING authorInput
    take title input

    DO
        FOR each BOOK* in listOfBooks
            IF GetTitle() == titleInput
                output a book with this title already exists
                set titleInput to empty
            END IF
        END FOR
    WHILE titleInput is empty

    take authorInput

    output titleInput and authorInput
    declare temporary CHAR confirmation

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input
    END WHILE

    IF confirmation == N or n
        output creation cancelled
        RETURN
    END IF

    add new book to list of books
END FUNCTION

FUNCTION RemoveBook()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION UpdateBook()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION GenerateDataReport()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION PrintDataReport()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION

FUNCTION HandleRequest()
    PLACEHOLDER PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER  PLACEHOLDER
END FUNCTION