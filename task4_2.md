``` mermaid

erDiagram
    USERS {
        int id PK
        string name
        string email
    }
    
    POSTS {
        int id PK
        string content
        int author FK
    }
    
    COMMENTS {
        int id PK
        string content
        int post_id FK
        int author FK
    }
    
    LIKES {
        int user_id FK
        int post_id FK
    }
    
    SUBSCRIPTIONS {
        int follower FK
        int following FK
    }
    
    USERS ||--o{ POSTS : writes
    USERS ||--o{ COMMENTS : writes
    POSTS ||--o{ COMMENTS : has
    USERS }o--o{ POSTS : likes
    USERS }o--o{ USERS : subscribes