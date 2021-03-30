 | Users               |           |                           |
|---------------------|-----------|---------------------------|
| column name         | data type | details                   |
| id                  | integer   | not null, primary key     |
| username            | string    | not null, indexed, unique |
| email               | string    | not null, indexed, unique |
| fname               | string    | not null                  |
| lname               | string    |                           |
| location            | string    |                           |
| gender              |           |                           |
| select_your_country |           | not null                  |
| birthday            | date      | not null                  |
|                     |           |                           |
| password_digest     | string    | not null                  |
| session_token       | string    | not null, indexed, unique |
| created_at          | datetime  | not null                  |
| updated_at          | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


| Reviews     |           |                                |
|-------------|-----------|--------------------------------|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* author_id references users
* index on author_id


| Ojos / likes       |           |                                |
|-------------|-----------|--------------------------------|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* review_id references reviews

|  drink_list |           |                                |
|:-----------:|:---------:|:------------------------------:|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

*user_id references user
*drink_id references drinks

|    drinks   |           |                       |
|:-----------:|:---------:|:---------------------:|
| column name | data type | details               |
| id          | integer   | not null, primary key |
| liker_id    | integer   | not null, foreign_key |
| review_id   | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

*liker_id references likes
*review_id references reviews
