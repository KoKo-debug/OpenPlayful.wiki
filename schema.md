### Users
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|first name      |string     |not null                 |
|last name       |string     |not null                 |
|email           |string     |not null, indexed, unique|
|primary location|string     |not null                 |
|password_digest |string     |not null                 |
|session_token   |string     |not null, indexed, unique|
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### Cafes
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### reviews
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|rating          |integer    |not null                 |
|body            |text       |not null                 |
|user id         |integer    |not null, primary key    |
|cafe id         |integer    |not null, primary key    |
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |