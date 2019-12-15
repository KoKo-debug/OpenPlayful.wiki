### Users
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|first_name      |string     |not null                 |
|last_name       |string     |not null                 |
|email           |string     |not null, indexed, unique|
|password_digest |string     |not null                 |
|session_token   |string     |not null, indexed, unique|
|location_id     |integer    |not null                 |
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### Cafes
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|name            |string     |not null                 |
|animal          |string     |not null                 |
|description     |text       |not null                 |
|cost            |integer    |not null, indexed        |
|averate_rating  |float      |indexed                  |
|number_reviews  |integer    |default 0                |
|address         |string     |not null                 |
|long            |float      |not null                 |   
|lat             |float      |not null                 | 
|location_id     |integer    |not null                 |
|phone number    |string     |not null                 |
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### reviews
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|rating          |integer    |not null                 |
|body            |text       |not null                 |
|overall         |integer    |not null, between 0 and 5|
|food            |integer    |not null, between 0 and 5|
|service         |integer    |not null, between 0 and 5|
|value           |integer    |not null, between 0 and 5|
|ambience        |integer    |not null, between 0 and 5|
|user_id         |integer    |not null, indexed, foreign key|
|cafe_id         |integer    |not null, indexed, foreign key|
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### favorites
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|user_id         |integer    |not null, indexed, foreign key|
|cafe_id         |integer    |not null, indexed, foreign key|
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### reservations
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
| id             |integer    |not null, primary key    |
|date            |date       |not null, indexed        |
|party_size      |integer    |not null                 |
|time            |time       |not null, indexed        |
|cancelled       |boolean    |not null, default false  |
|user_id         |integer    |not null, indexed, foreign key|
|cafe_id         |integer    |not null, indexed, foreign key|
|created_at      |datetime   |not null                 |
|updated_at      |datetime   |not null                 |

### locations
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
|id              |integer    |not null, primary key    |   
|name            |string     |not null, indexed        | 
|lat             |float      |not null                 |  
|long            |float      |not null                 |   

### photos
| Column Name    | Data Type | Details                 | 
|----------------|-----------|-------------------------|
|id              |integer    |not null, primary key    |
|url             |string     |not null                 |    
|cafe_id         |integer    |not null                 |  
