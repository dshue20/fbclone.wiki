# users

| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# posts

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| body            | string        | not null                       |
| user_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# likes

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| post_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# comments

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| body            | string        | not null                       |
| user_id         | integer       | not null, indexed, foreign key |
| post_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |