# Database Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `profiles`

| **column name**     | **data type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `name`              | string        | not null, indexed, unique      |
| `user_id`           | integer       | not null, indexed, foreign key |
| `language`          | string        | not null, unique               |
| `maturity settings` | string        | not null, unique               |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

## `videos`

| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | not null, primary key         |
| `title`         | string        | not null, indexed             |
| `year`          | integer       | not null                      |
| `description`   | text          | not null                      |
| `runtime`       | string        | not null                      |
| `cast`          | string        | not null                      |
| `creators`      | string        | not null                      |
| `genre_id`      | integer       | not null, unique, foreign key |
| `created_at`    | datetime      | not null                      |
| `updated_at`    | datetime      | not null                      |

## `genres`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |