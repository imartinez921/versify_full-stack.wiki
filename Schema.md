# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many playlists`
* `has_many likes` (stretch feature)

## `songs`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `title`     | string    | not null                       |
| `album_id`  | integer   | not null, indexed, foreign key |
| `artist_id` | integer   | not null, indexed, foreign key |
* `album_id` references `albums`
* `artist_id` references `artists`
* index on `album_id`
* index on `artist_id`


## `playlists`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, indexed, unique      |
| `user_id`    | integer   | not null, indexed, foreign key |
| `song_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `song_id` references `songs`
* index on `user_id`
* index on `song`
* `belongs_to user`
* `has_many songs`

## `queue`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `song_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `song_id` references `songs`
* index on `song_id`

## `liked songs` (stretch feature)
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `song_id`    | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* This is a joins table.
* `song_id` references `songs`
* `user_id` references `users`
* index on `[:song_id, :user_id], unique: true`
* `belongs_to song`
* `belongs_to user`



