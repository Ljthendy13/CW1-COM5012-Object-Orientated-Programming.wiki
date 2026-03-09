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
    declare preset user pointers of types MEMBER*, LIBRARIAN* and ADMINISTRATOR*, with preset usernames and passwords
    push preset users into listOfUsers

    declare preset book pointers of types BOOK* with preset authors and titles
    push preset books into listOfBooks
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

    declare temporary USER* userPointer
    add userPointer to end of listOfUsers
    set currentUser to userPointer
    delete userPointer data
END FUNCTION

FUNCTION Login()
    declare temporary variables STRING usernameInput, STRING passwordInput, USER* thisUserPointer, BOOL complete and INT passwordAttempts
    take usernameInput
    
    FOR each USER* in listOfUsers
        IF GetUsername() == usernameInput
            assign current user to thisUserPointer
        END IF
    END FOR

    IF thisUserPointer is still empty
        output account not found
        RETURN
    END IF

    WHILE complete == FALSE AND passwordAttempts < 3
        take passwordInput
        IF thisUserPointer GetPassword() == passwordInput
            set complete to TRUE
        ELSE
            output incorrect password
        END IF

        IF passwordAttempts == 3
            output too many attempts
            RETURN
        END IF
    END WHILE

    output login completed
    set currentUser to thisUserPointer
    delete thisUserPointer data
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