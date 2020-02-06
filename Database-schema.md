# Database schema

## `users`

| column name       | data type | details |
| -----------       | --------- | ------- |
| `id`              | integer   | not null, primary key |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `todos`

| column name             | data type | details |
| -----------             | --------- | ------- |
| `id`                    | integer   | not null, primary key |
| `user_id`               | integer   | not null, indexed, foreign key |
| `title`                 | string    | not null |
| `body`                  | string    | not null |
| `done`                  | boolean   | not null |

* `user_id` references `users`
* index on `user_id`

## `steps`

| column name   | data type | details |
| -----------   | --------- | ------- |
| `id`          | integer   | not null, primary key |
| `todo_id`     | integer   | not null, indexed, foreign key |
| `title`       | string    | not null |
| `body`        | string    | not null |
| `done`        | boolean   | not null |

* `todo_id` references `todos`
* index on `todo_id`