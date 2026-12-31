# Quora Clone – Entity Relationship Diagrams (ERD)

## 1. Basic ER Diagram

This diagram represents the main question-and-answer functionality of the platform.

```mermaid
erDiagram
    USER ||--o{ QUESTION : asks
    USER ||--o{ ANSWER : writes
    USER ||--o{ COMMENT : writes
    QUESTION ||--o{ ANSWER : has
    ANSWER ||--o{ COMMENT : has

    USER {
        int user_id PK
        string username
        string email
        string password
    }

    QUESTION {
        int question_id PK
        string title
        string description
        int user_id FK
    }

    ANSWER {
        int answer_id PK
        string content
        int user_id FK
        int question_id FK
    }

    COMMENT {
        int comment_id PK
        string content
        int user_id FK
        int answer_id FK
    }
```

### Relationships

- One user can ask multiple questions.
- One user can write multiple answers.
- One question can have multiple answers.
- One user can write multiple comments.
- One answer can have multiple comments.

---

## 2. Group Management ER Diagram

This diagram represents group creation and membership functionality.

```mermaid
erDiagram
    USER ||--o{ GROUP : creates
    USER ||--o{ GROUP_MEMBER : joins
    GROUP ||--o{ GROUP_MEMBER : contains

    GROUP {
        int group_id PK
        string group_name
        string description
        int creator_id FK
    }

    GROUP_MEMBER {
        int id PK
        int user_id FK
        int group_id FK
    }
```

### Relationships

- One user can create multiple groups.
- One group can have multiple members.
- One user can join multiple groups.
- GROUP_MEMBER connects users and groups.

---

## 3. Business Profile ER Diagram

This diagram represents business profiles, posts, and advertisements.

```mermaid
erDiagram
    USER ||--o| BUSINESS_PROFILE : owns
    BUSINESS_PROFILE ||--o{ POST : publishes
    BUSINESS_PROFILE ||--o{ ADVERTISEMENT : creates

    BUSINESS_PROFILE {
        int business_id PK
        int user_id FK
        string company_name
        string description
    }

    POST {
        int post_id PK
        int business_id FK
        string content
    }

    ADVERTISEMENT {
        int ad_id PK
        int business_id FK
        string title
        string status
    }
```

### Relationships

- One user can own one business profile.
- One business profile can publish multiple posts.
- One business profile can create multiple advertisements.

---

## 4. User Following ER Diagram

This diagram represents the functionality of following other users.

```mermaid
erDiagram
    USER ||--o{ FOLLOW : follows
    USER ||--o{ FOLLOW : followed_by

    FOLLOW {
        int follow_id PK
        int follower_id FK
        int following_id FK
    }
```

### Relationships

- One user can follow multiple users.
- One user can be followed by multiple users.
- FOLLOW connects two users.

---

