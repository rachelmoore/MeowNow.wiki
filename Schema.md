# Database Schema

## `users`
| column name     | data type     | details                       |
| --------------- |---------------| ------------------------------|
| id              | integer       | not null, primary key         |
| username        | string        | not null, indexed, unique     |
| email           | string        | not null, indexed, unique     |
| display_name    | string        | not null                      |
| bio             | string        | not null                      |
| password_digest | string        | not null                      |
| session_token   | string        | not null, indexed, unique     |
| created_at      | datetime      | not null                      |
| updated_at      | datetime      | not null                      |


## `reviews`
| column name     | data type     | details                        |
| --------------- |---------------| -------------------------------|
| id              | integer       | not null, primary key          |
| author_id       | integer       | not null, indexed, foreign_key |
| location_id     | integer       | not null, indexed, foreign_key |
| title           | string        | not null                       |
| body            | string        | not null                       |
| rating          | integer       | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |


## `locations`
| column name     | data type     | details                        |
| --------------- |---------------| -------------------------------|
| id              | integer       | not null, primary key          |
| location_name   | string        | not null                       |
| street_address  | string        | not null                       |
| city            | string        | not null                       |
| state           | string        | not null                       |
| phone           | integer       | not null                       |
| website         | string        | not null                       |
| latitude        | float         |                                |
| longitude       | float         |                                |
| num_cats        | integer       | not null                       |
| free            | string        | not null                       |
| adoptable       | string        | not null                       |
| img_url         | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## `cats`
| column name     | data type     | details                        |
| --------------- |---------------| -------------------------------|
| id              | integer       | not null, primary key          |
| location_id     | integer       | not null, indexed, foreign_key |
| img_url         | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |