# Pseudocode
## User Function Descriptions

````
FUNCTION GetUsername()
    RETURN username;

FUNCTION SetPassword(string passIn)
    password = passIn;

FUNCTION GetPassword()
    RETURN password;

FUNCTION GetID()
    RETURN ID;
````

## System Function Descriptions

````
FUNCTION Initialise()
    declare preset user pointers of types MEMBER*, LIBRARIAN* and ADMINISTRATOR*, with preset usernames and passwords
    push preset users into listOfUsers

    declare preset book pointers of types BOOK* with preset authors and titles
    push preset books into listOfBooks

FUNCTION Register()
    declare temporary variables STRING usernameInput, STRING passwordInput, INT id
    take username input

    DO
        FOR each USER* in listOfUsers
            IF GetUsername() == usernameInput
                output a user with this name already exists
                set usernameInput to empty
    WHILE usernameInput is empty

    take passwordInput

    assign id a random number between 0 and 9999

    output usernameInput and passwordInput
    declare temporary CHAR confirmation

    WHILE confirmation != Y or y or N or n
        output confirmation question
        take confirmation input

    if confirmation == N or n
        output registration cancelled
        RETURN

    output confirmation of creation and id

    declare temporary USER* userPointer
    add userPointer to end of listOfUsers
    set currentUser to userPointer
    delete userPointer data

FUNCTION Login()
    declare temporary variables STRING usernameInput, STRING passwordInput, USER* thisUserPointer, BOOL complete and INT passwordAttempts
    take usernameInput
    
    FOR each USER* in listOfUsers
        IF GetUsername() == usernameInput
            assign current user to thisUserPointer

    IF thisUserPointer is still empty
        output account not found
        RETURN

    WHILE complete == FALSE AND passwordAttempts < 3
        take passwordInput
        IF thisUserPointer GetPassword() == passwordInput
            set complete to TRUE
        ELSE
            output incorrect password

        IF passwordAttempts == 3
            output too many attempts
            RETURN

    output login completed
    set currentUser to thisUserPointer
    delete thisUserPointer data

FUNCTION SendDueAlert()
    IF currentUser.numberOfBorrowedBooks != 0
        FOR each BOOK* in currentUser.borrowedBooks
            output title and dueDate
        
        declare temporary CHAR confirmation
        output confirmation request
        take confirmation
    RETURN

FUNCTION SendOverdueAlert()
    IF currentUser.numberOfBorrowedBooks != 0
        FOR each BOOK* in currentUser.borrowedBooks
            IF dueDate < currentDate
                output title and return demand
        
        declare temporary CHAR confirmation
        output confirmation request
        take confirmation
    RETURN

FUNCTION SendReserveAlert()
    FOR each REQUEST* in listOfRequests
        IF GetRequestee() = currentUser.GetUsername()
            output title and new due date

    RETURN

FUNCTION GetListOfUsers()
   RETURN listOfUsers

FUNCTION GetListOfBooks()
    RETURN listOfBooks

FUNCTION GetListOfRequests()
    RETURN listOfBooks

FUNCTION GetListOfRules()
    RETURN listOfBooks