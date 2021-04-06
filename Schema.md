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
| password_digest     | string    | not null                  |
| session_token       | string    | not null, indexed, unique |
| created_at          | datetime  | not null                  |
| updated_at          | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


|   Reviews   |           |                                |
|:-----------:|:---------:|:------------------------------:|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| rating      | float     | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| drink_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* drink_id references drinks
* index on author_id
* index on drink_id


| drinks      |           |                       |
|-------------|-----------|-----------------------|
| column name | data type | details               |
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    | not null              |
| abv         | integer   |                       |
| base_spirit | string    | not null              |
| bar_id      | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* bar_id references bars

| bars        |           |                       |
|-------------|-----------|-----------------------|
| column name | data type | details               |
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| location    | string    | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
