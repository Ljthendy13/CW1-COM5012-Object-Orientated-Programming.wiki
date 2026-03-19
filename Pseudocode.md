# About Pseudocode

Defining the system's Pseudocode was the step that finalised the version of the system used in the full development.

Pseudocode has never been a part of the process I have engaged with particularly closely, so learning about the proper syntax and figuring out how everything would work before implementing it in code was a welcome fresh experience.

Initially I created the declarations in pseudocode directly proportional to how I hade defined them in the class diagram, however as I proceeded to define the descriptions of the functions, I quickly realised that I had identified the wrong classes or attributes for some of the functions used, or would need additional getters or setters in some situations.

By the end, multiple parts of the system had been completely overhauled into the final positions represented below and in the final class diagram on the previous page. I thankfully encountered minimal issues when transferring the below pseudocode into C++ code in Visual Studio, which meant that the structure I had defined was successful and deepened my appreciation for the design stage of development.

# User Function Descriptions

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
    declare temporary variables STRING newPass, STRING oldPass
    
    take oldPass input
    IF oldPass != currentUser.GetPassword()
        output incorrect password
        RETURN
    END IF

    take newPass input

    declare temporary CHAR confirmation

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input
    END WHILE

    IF confirmation == N or n
        output password change cancelled
        RETURN
    END IF

    currentUser.SetPassword(newPass)
END FUNCTION
````

# System Function Descriptions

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
            IF GetHandled() = TRUE
                output title and new due date
            END IF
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

# Member Function Descriptions

````
FUNCTION GetNumberOfBorrowedBooks()
    RETURN numberOfBorrowedBooks
END FUNCTION

FUNCTION GetBorrowedBooks()
    RETURN borrowedBooks
END FUNCTION

FUNCTION ViewBorrowedBooks()
    FOR each BOOK* in borrowedBooks
        output title, author and due date, along with a number assigned to that book
    END FOR
END FUNCTION

FUNCTION SearchForBookTitle()
    declare temporary STRING titleInput

    FOR each BOOK* in listOfBooks
        IF GetTitle() == titleInput
            output this book's title, author and availability, if unavailable also output due date. Also with a number assigned to that book
            RETURN
        END IF
    END FOR

    output could not find book with that title
END FUNCTION

FUNCTION SearchForBookAuthor()
    declare temporary STRING authorInput and BOOL foundAny

    FOR each BOOK* in listOfBooks
        IF GetAuthor() == authorInput
            output this book's title, author and availability, if unavailable also output due date. Also with a number assigned to that book
            IF foundAny == FALSE
                foundAny = TRUE
            END IF
        END IF
    END FOR

    IF foundAny == FALSE
        output could not find books by that author
    END IF
END FUNCTION

FUNCTION ReturnBook()
    declare temporary selection INT choice
    ViewBorrowedBooks()
    output ask for selection

    for BOOK* corresponding to selection, SetAvailability(TRUE)
END FUNCTION

FUNCTION BorrowBook()
    declare temporary selection INT choice
    output ask for search by title or author

    IF choice == 1
        SearchForBookTitle()
    ELSE IF
        SearchForBookAuthor()
    ELSE
        output invalid input
    END IF

    output ask for which book confirmation
    BOOK* SetAvailability(FALSE)
    BOOK* SetDueDate(ruleBorrowLength)
END FUNCTION

FUNCTION RequestReserveBook()
    declare temporary selection INT choice
    output ask for search by title or author

    IF choice == 1
        SearchForBookTitle()
    ELSE IF
        SearchForBookAuthor()
    ELSE
        output invalid input
    END IF

    output ask for which book confirmation
    push new request onto mainSystem listOfRequests with parameters of type reserve, currentUser.GetUsername() and this BOOK* title 
END FUNCTION
````

# Librarian Function Descriptions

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
    declare temporary selection INT choice
    output ask for search by title or author

    IF choice == 1
        SearchForBookTitle()
    ELSE IF
        SearchForBookAuthor()
    ELSE
        output invalid input
    END IF

    output ask for which book confirmation
    FOR each BOOK* in listOfBooks
        IF (current loop BOOK*)GetTitle() = (selected BOOK*)GetTitle() 
            listOfBooks.erase(current loop BOOK*)
        END IF
    END FOR
END FUNCTION

FUNCTION UpdateBook()
    declare temporary selection INT choice
    output ask for search by title or author

    IF choice == 1
        SearchForBookTitle()
    ELSE IF
        SearchForBookAuthor()
    ELSE
        output invalid input
    END IF

    output ask for which book confirmation

    declare temporary variables STRING titleInput, STRING authorInput

    output ask for changing title or author
    output asking for what choice should change to (and put into titleInput or authorInput)

    IF changing title
        FOR each BOOK* in listOfBooks
            IF (current loop BOOK*)GetTitle() = (selected BOOK*)GetTitle() 
                current loop BOOK*.SetTitle(titleInput)
            END IF
        END FOR
    ELSE IF changing author
        FOR each BOOK* in listOfBooks
            IF (current loop BOOK*)GetTitle() = (selected BOOK*)GetTitle() 
                current loop BOOK*.SetAuthor(authorInput)
            END IF
        END FOR
    END IF
END FUNCTION

FUNCTION GenerateDataReport()
    FOR each BOOK* in mainSystem.listOfBooks
        IF dueDate < currentDate
            push book onto dataReport
        END IF
    END FOR
END FUNCTION

FUNCTION PrintDataReport()
    FOR each BOOK* in dataReport
        output title, author and overdue
    END FOR
END FUNCTION

FUNCTION ViewRequests()
    FOR each REQUEST* in mainSystem.listOfRequests
        output type, requestee and relatedBook
    END FOR
END FUNCTION

FUNCTION HandleRequest()
    declare temporary selection INT choice
    ViewRequests()
    output request selection question

    selected REQUEST*.SetHandled(TRUE)
END FUNCTION
````

# Administrator Function Descriptions

````
FUNCTION SetRule()
    declare temporary STRING newDescription
    output ask for descriptiong

    declare temporary CHAR confirmation 

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input
    END WHILE

    IF confirmation == N or n
        output creation cancelled
        RETURN
    END IF

    push new rule onto mainSystem listOfRules with newDescription as SetDescription()
END FUNCTION

FUNCTION EditRule()
    FOR each RULE* in mainSystem.listOfRules
        output description
    END FOR

    declare temporary selection INT choice
    output rule selection question

    declare temporary variable STRING descriptionInput
    output asking for what description should change to (and put into descriptionInput)

    FOR each RULE* in listOfRules
        IF (current loop RULE*)GetDescription() = (selected RULE*)GetDescription() 
            IF (current loop RULE*.GetAssociatedValue() != NULL)
                declare temporary variable INT valueInput
                output ask for value change (and put into valueInput)
                RULE*.SetAssociatedValue(valueInput)
            END IF
        END IF
    END FOR

    selected RULE*.SetDescription(descriptionInput)
END FUNCTION

FUNCTION RemoveRule()
    FOR each RULE* in mainSystem.listOfRules
        output description
    END FOR

    declare temporary selection INT choice
    output rule selection question

    declare temporary CHAR confirmation 

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input
    END WHILE

    IF confirmation == N or n
        output creation cancelled
        RETURN
    END IF

    FOR each RULE* in listOfRules
        IF (current loop RULE*)GetDescription() = (selected RULE*)GetDescription() 
            listOfRules.erase(current loop RULE*)
        END IF
    END FOR
END FUNCTION

FUNCTION ManageMemberData()
    declare temporary selection INT choice
    output ask if want to view members or remove members

    FOR each USER* in listOfUsers
        IF GetTypeOfUser() == 0
            output username and ID
        END IF
    END FOR

    IF choice == 1
        output ask for member to remove

        declare temporary CHAR confirmation 

        WHILE confirmation != Y or y or N or n
            output confirmation question
            take confirmation input
        END WHILE

        IF confirmation == N or n
            output deletion cancelled
            RETURN
        END IF

        FOR each USER* in listOfUsers
            IF (current loop USER*)GetUsername() = (selected User*)GetUsername() 
                listOfUsers.erase(current loop USER*)
            END IF
        END FOR
    END IF    
END FUNCTION

FUNCTION ManageLibrarianData()
    declare temporary selection INT choice
    output ask if want to view librarians, add librarians or remove librarians
    FOR each USER* in listOfUsers
        IF GetTypeOfUser() == 1
            output username and ID
        END IF
    END FOR

    IF choice == 1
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
    END IF

    IF choice == 2
        output ask for member to remove

        declare temporary CHAR confirmation 

        WHILE confirmation != Y or y or N or n
            output confirmation question
            take confirmation input
        END WHILE

        IF confirmation == N or n
            output deletion cancelled
            RETURN
        END IF

        FOR each USER* in listOfUsers
            IF (current loop USER*)GetUsername() = (selected User*)GetUsername() 
                listOfUsers.erase(current loop USER*)
            END IF
        END FOR
    END IF    
END FUNCTION
````

# Book Function Descriptions

````
FUNCTION GetTitle()
    RETURN title
END FUNCTION

FUNCTION SetTitle(string titleInp)
    title = titleInp
END FUNCTION

FUNCTION GetAuthor()
    RETURN author
END FUNCTION

FUNCTION SetAuthor(string authorInp)
    author = authorInp
END FUNCTION

FUNCTION SetAvailability(bool availCheck)
    availability = availCheck
END FUNCTION

FUNCTION GetAvailability()
    RETURN availability
END FUNCTION

FUNCTION SetDueDate(int days)
    define AUTO now as system clock now
    set dueDate to now + hours(days * 24)
END FUNCTION

FUNCTION GetDueDate()
    define AUTO now as system clock now
    define AUTO trueDue as dueDate - now
    RETURN trueDue.count duration cast to hours, static cast to double
END FUNCTION
````

# Request Function Descriptions

````
FUNCTION GetType()
    RETURN type
END FUNCTION

FUNCTION GetRequestee()
    RETURN requestee
END FUNCTION

FUNCTION GetRelatedBook()
    RETURN relatedBook
END FUNCTION

FUNCTION SetHandled(bool handledCheck)
    handled = handledCheck
END FUNCTION

FUNCTION GetHandled()
    RETURN handled
END FUNCTION
````

# Rule Function Descriptions

````
FUNCTION GetDescription()
    RETURN description
END FUNCTION

FUNCTION SetDescription(string descriptionInp)
    description = descriptionInp
END FUNCTION

FUNCTION GetAssociatedValue()
    RETURN associatedValue
END FUNCTION

FUNCTION SetAssociatedValue(int associatedInput)
    associatedValue = associatedInput
END FUNCTION