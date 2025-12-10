 ```mermaid 

classDiagram
    class Book {
        -String title
        -String author
        -String ISBN
        -Boolean isAvailable
        +borrow()
        +return()
    }

    class User {
        -String name
        -String userId
        -Book[] borrowedBooks
        +borrowBook()
        +returnBook()
    }

    class Library {
        -Book[] books
        -User[] users
        +addBook()
        +registerUser()
    }

    User "*" -- "*" Book : borrows
    Library "1" o-- "*" Book : contains
    Library "1" o-- "*" User : manages
    ```