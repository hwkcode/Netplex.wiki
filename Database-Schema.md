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

- `user` has_many `profiles`

## `profiles`

| **column name**     | **data type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `name`              | string        | not null, indexed, unique      |
| `user_id`           | integer       | not null, indexed, foreign key |
| `language_id`       | integer       | not null, unique               |
| `maturity_rating_id`| integer       | not null, unique               |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

- `profiles` belong_to `user`

## `videos`

| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `id`                 | integer       | not null, primary key          |
| `title`              | string        | not null, indexed, unique      |
| `year`               | integer       | not null                       |
| `description`        | text          | not null                       |
| `runtime`            | integer       | not null                       |
| `episode_id`         | integer       | indexed, foreign key           |
| `actor_id`           | integer       | not null, indexed, foreign key |
| `genre_id`           | integer       | not null, indexed, foreign key |
| `maturity_rating_id` | integer       | not null, indexed, foreign key |
| `keyword_id`         | integer       | not null, indexed, foreign key |
| `creator_id`         | integer       | indexed, foreign key           |
| `writer_id`          | integer       | indexed, foreign key           |
| `director_id`        | integer       | indexed, foreign key           |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |

- `videos` belong_to `genre` <br>
- `video` has_many `actors`
- `creators` for TV shows <br>
- `writers`, `directors` for movies

## `episodes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, indexed     |
| `description`   | text          | not null              |
| `runtime`       | integer       | not null              |
| `video_id`      | integer       | not null              |
| `season`        | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

`title` has default values (ex: Episode 1)

## `genres`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- `genre` has_many `videos`

## `actors`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `video_id`      | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `creators`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `directors`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `writers`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `maturity_ratings`

| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `maturity_rating` | string        | not null, indexed     |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |

## `languages`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `language`      | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `keywords`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `keyword`       | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `my_lists`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `video_id`      | integer       | not null, foreign key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
