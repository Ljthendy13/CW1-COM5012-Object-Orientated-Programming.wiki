# Pseudocode
````
class User
{
protected:
    string username
    string password
    int id
public:
    User(username, password, id) : username(username), password(password), id(id) {}
    virtual ~User()
    string GetUsername()
    void SetPassword(string)
    string GetPassword()
    int GetID()
    void Login()
    void ChangePassword()
    void ViewAllBooks()
}

class Member : public User
{

}

class Librarian : public User
{

}

class Administrator : public User
{

}

class System
{

}

class Book
{

}

class Request
{

}

class Rule
{

}