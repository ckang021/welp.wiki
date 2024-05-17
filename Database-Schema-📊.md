# **Database Schema** 📊

<img width="781" alt="Welp DB schema" src="https://github.com/ckang021/welp/assets/143563900/83c58dca-caae-4866-b9cb-a839781118f5">


## `users`

| column name      | data type    | details                   |
|------------------|--------------|---------------------------|
| id               | integer      | not null, primary key     |
| first_name       | string (30)  | not null                  |
| last_name        | string (30)  | not null                  |
| username         | string(20)   | not null, unique          |
| email            | string(30)   | not null, unique          |
| hashed_password  | string(20)   | not null, unique          |
| city             | string       |                           |
| state            | string       |                           |
| preview_image    | string       |                           |
| created_at       | datetime     | not null                  |
| updated_at       | datetime     | not null                  |

## `categories`
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | string(20)   | not null              |

## `businesses`

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| owner_id       | integer      | not null, foreign key |
| category_id    | integer      | not null, foreign key |
| name           | string(20)   | not null              |
| address        | string       | not null              |
| city           | string       | not null              |
| state          | string       | not null              |
| category       | string       | not null              |
| hours          | string       | not null              |
| description    | string(200)  | not null              |
| preview_image  | string       | not null              |
| created_at     | datetime     | not null              |
| updated_at     | datetime     | not null              |

* `owner_id` references `users` table
* `category_id` references `categories` table

## `business_images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| business_id   | integer   | not null              |
| url           | string    | not null              |


* `business_id` references `businesses` table

## `reviews`

| column name   | data type    | details                        |
|---------------|--------------|--------------------------------|
| id            | integer      | not null, primary key          |
| user_id       | integer      | not null, foreign key          |
| business_id   | integer      | not null, foreign key          |
| review        | string(200)  | not null                       |
| star_rating   | integer      | not null                       |
| created_at    | datetime     | not null                       |
| updated_at    | datetime     | not null                       |

* `user_id` references `users` table
* `business_id` references `businesses` table

