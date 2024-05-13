# **Database Schema**

## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| first_name     | string    | not null                  |
| last_name      | string    | not null                  |
| username       | string    | not null,                 |
| email          | string    | not null, unique          |
| hash_password  | string    | not null, unique          |
| created_at     | datetime  | not null                  |
| updated_at     | datetime  | not null                  |

## `businesses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        | string    | not null              |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| description | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `fauxcomments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| fauxCommentId | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `fauxCommentId` references `fauxcomments` table

## `fauxlikes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| fauxTweetId   | integer   | indexed, foreign key           |
| fauxCommentId | integer   | indexed, foreign key           |

* `userId` references `users` table
* `fauxTweetId` references `fauxtweets` table
* `fauxCommentId` references `fauxcomments` table
