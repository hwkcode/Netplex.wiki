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

- `user_id` references `users`
- `language_id` references `languages`
- `maturity_rating_id` references `maturity_ratings`
- `profiles` belong_to `user`

## `tv_and_movies`

| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `id`                 | integer       | not null, primary key          |
| `title`              | string        | not null, indexed, unique      |
| `year`               | integer       | not null                       |
| `description`        | text          | not null                       |
| `type`               | string        | not null, indexed              |
| `runtime`            | integer       |                                |
| `season`             | integer       |                                |
| `genre_id`           | integer       | not null, indexed, foreign key |
| `maturity_rating_id` | integer       | not null, indexed, foreign key |
| `language_id`        | integer       | not null, unique               |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |

- `movies` has_many `actors`, `genres`, `keywords`, `writers`, `directors`  <br>
- `movies` belong_to `maturity_rating`
- `type` = ['tv_show', 'movie']

:link:  `actor_id` references `actors`<br>
:link:  `genre_id` references `genres`<br>
:link:  `maturity_rating_id` references `maturity_ratings`<br>
:link:  `keyword_id` references `keywords`<br>
:link:  `creator_id` references `creators`<br>
- `tv_shows` has_many `episodes`, `actors`, `genres`, `creators`, `keywords`  <br>
- `tv_shows` belong_to `maturity_rating`

## `episodes`

| **column name**       | **data type** | **details**           |
|-----------------------|---------------|-----------------------|
| `id`                  | integer       | not null, primary key |
| `title`               | string        | not null, indexed     |
| `description`         | text          | not null              |
| `runtime`             | integer       | not null              |
| `tv_and_movies_id`    | integer       | not null, foreign key |
| `season`              | integer       | not null              |
| `created_at`          | datetime      | not null              |
| `updated_at`          | datetime      | not null              |

- `tv_show_id` references `tv_shows`
- `episodes` belong_to `tv_shows` <br>
- `title` has default values (ex: Episode 1)

## `genres`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `genre` has_many `movies`, `tv_shows`

## `cast_and_crew`

| **column name**    | **data type** | **details**           |
|--------------------|---------------|-----------------------|
| `id`               | integer       | not null, primary key |
| `name`             | string        | not null, indexed     |
| `role`             | string        | not null, indexed     |
| `tv_and_movies_id` | integer       | indexed, foreign key  |
| `created_at`       | datetime      | not null              |
| `updated_at`       | datetime      | not null              |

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
| `movie_id`      | integer       | foreign key                    |
| `tv_show_id`    | integer       | foreign key                    |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `movie_id` references `movies`
- `tv_show_id` references `tv_shows`
- `user_id` references `users`

## Joins Tables

## `tv_and_movies_keywords`

| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `keyword_id`         | integer       | not null, indexed, foreign key |
| `tv_and_movies_id`   | integer       | not null, indexed, foreign key |

## `tv_and_movies_cast_and_crew`

| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `cast_and_crew_id`   | integer       | not null, indexed, foreign key |
| `tv_and_movies_id`   | integer       | not null, indexed, foreign key |




