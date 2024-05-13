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

## `business_images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| business_id   | integer   | not null              |
| url           | string    | not null              |
| preview       | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `business_id` references `businesses` table

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| business_id   | integer   | not null, foreign key          |
| review        | string    |                                |
| rating        | integer   |                                |

* `user_id` references `users` table
* `business_id` references `businesses` table

