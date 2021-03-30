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



| Reviews     |           |                                |
|-------------|-----------|--------------------------------|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

| Ojos        |           |                                |
|-------------|-----------|--------------------------------|
| column name | data type | details                        |
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |