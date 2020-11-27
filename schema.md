# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `email`           |  string   | not null, indexed, unique |
| `username`        |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique: true`
- index on `username, unique: true`
- index on `session_token, unique: true`

## `songs`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `artist_id`   | string    | not null, indexed, foreign key |
| `genre`       | string    | not null                       |
| `description` | text      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `artist_id` references `users`
- index on `artist_id`
- index on `audio_url, unique:true`

## `comments`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `song_id`    | integer   | not null, indexed, foreign key |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `author_id` references `users`
- `song_id` references `songs`

## `likes`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `song_id`    | integer   | not null, indexed, foreign key |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `author_id` references `users`
- `song_id` references `songs`
