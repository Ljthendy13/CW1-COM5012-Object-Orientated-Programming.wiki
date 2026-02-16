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