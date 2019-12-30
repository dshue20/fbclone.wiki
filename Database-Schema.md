# users

| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| fname           | string        | not null                  |
| lname           | string        | not null                  |
| birthday        | date          | not null                  |
| gender          | string        | not null                  |
| bio             | text          |                           |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# posts

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| body            | text          | not null                       |
| user_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# likes

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| likeable_type   | string        | not null                       |
| likeable_id     | integer       | not null, foreign key          |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# comments

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| body            | text          | not null                       |
| user_id         | integer       | not null, indexed, foreign key |
| commentable_type| string        | not null                       |
| commentable_id  | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# friendships

| **column name** | **data type** | **details**                    |
| --------------- |:-------------:| ------------------------------ |
| id              | integer       | not null, primary key          |
| requestor_id    | integer       | not null, indexed, foreign key |                       |
| receiver_id     | integer       | not null, indexed, foreign key |
| status          | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |