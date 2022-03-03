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
| `maturity_rating_id` | integer       | not null, foreign key          |
| `language_id`        | integer       | not null, foreign key          |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |

- `genre_id` references `genres`<br>
- `maturity_rating_id` references `maturity_ratings`<br>
- `language_id` references `languages`<br>
- `tv_shows` belong_to `genres`, `maturity_rating`, `languages` <br>
- `type`: ['tv_show', 'movie']

## `episodes`

| **column name**       | **data type** | **details**           |
|-----------------------|---------------|-----------------------|
| `id`                  | integer       | not null, primary key |
| `title`               | string        | not null, indexed     |
| `description`         | text          | not null              |
| `runtime`             | integer       | not null              |
| `tv_and_movie_id`     | integer       | not null, foreign key |
| `season`              | integer       | not null              |
| `created_at`          | datetime      | not null              |
| `updated_at`          | datetime      | not null              |

- `tv_and_movie_id` references `tv_and_movies`
- `episodes` belong_to `tv_and_movies` <br>
- `title` has default values (ex: Episode 1)

## `genres`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `genre` has_many `tv_and_movies`

## `cast_and_crew`

| **column name**    | **data type** | **details**           |
|--------------------|---------------|-----------------------|
| `id`               | integer       | not null, primary key |
| `name`             | string        | not null, indexed     |
| `role`             | string        | not null, indexed     |
| `created_at`       | datetime      | not null              |
| `updated_at`       | datetime      | not null              |

- `role`: ['actor', 'director', 'creator', 'writer']

## `maturity_ratings`

| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `maturity_rating` | string        | not null, indexed     |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |

- `maturity ratings` has_many `tv_and_movies`

## `languages`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `language`      | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- `languages` has_many `tv_and_movies`

## `keywords`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `keyword`       | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `my_lists`

| **column name**    | **data type** | **details**                    |
|--------------------|---------------|--------------------------------|
| `id`               | integer       | not null, primary key          |
| `tv_and_movies_id` | integer       | not null, indexed, foreign key |
| `user_id`          | integer       | not null, indexed, foreign key |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |

- `tv_and_movie_id` references `tv_and_movies`
- `user_id` references `users`
- [`tv_and_movie_id`, `user_id`], unique: true

## Joins Tables

## `videos_keywords`

| **column name**      | **data type** | **details**                            |
|----------------------|---------------|----------------------------------------|
| `id`                 | integer       | not null, primary key                  |
| `keyword_id`         | integer       | not null, indexed, unique, foreign key |
| `tv_and_movie_id`    | integer       | not null, indexed, unique, foreign key |
| `created_at`         | datetime      | not null                               |
| `updated_at`         | datetime      | not null                               |

- `tv_and_movie_id` references `tv_and_movies`
- `keyword_id` references `tv_and_movies`

## `videos_company`

| **column name**      | **data type** | **details**                            |
|----------------------|---------------|----------------------------------------|
| `id`                 | integer       | not null, primary key                  |
| `cast_and_crew_id`   | integer       | not null, indexed, unique, foreign key |
| `tv_and_movie_id`    | integer       | not null, indexed, unique, foreign key |
| `created_at`         | datetime      | not null                               |
| `updated_at`         | datetime      | not null                               |

- `tv_and_movie_id` references `tv_and_movies`
- `cast_and_crew_id` references `cast_and_crew`

## `videos_genres`

| **column name**      | **data type** | **details**                            |
|----------------------|---------------|----------------------------------------|
| `id`                 | integer       | not null, primary key                  |
| `genre_id`           | integer       | not null, indexed, unique, foreign key |
| `tv_and_movie_id`    | integer       | not null, indexed, unique, foreign key |
| `created_at`         | datetime      | not null                               |
| `updated_at`         | datetime      | not null                               |

- `tv_and_movie_id` references `tv_and_movies`
- `genre_id` references `genres`


