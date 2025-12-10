``` mermaid

graph TB
    subgraph "Frontend"
        A[React]
        B[Redux]
        C[Router]
    end
    
    subgraph "Backend"
        D[Node.js]
        E[Express]
        F[MongoDB]
    end
    
    subgraph "Внешние сервисы"
        G[Stripe]
        H[SendGrid]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E -.-> G
    E -.-> H
