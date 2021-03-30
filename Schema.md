# ****| Users               |           |                           |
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