# Database Schema

## `users`
| column name   | data type     | details                   |
| ------------- |:-------------:| -------------------------:|
| id            | integer       | not null, primary key     |
| username      | string        | not null, indexed         |
| email         | string        | not null, indexed, unique |
| display_name  | string        | not null                  |
| bio           | string        | not null                  |

