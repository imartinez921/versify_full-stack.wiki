# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many playlists`
* `has_many likings` (stretch feature)


## `songs`
| column name  | data type | details                         |
|--------------|-----------|---------------------------------|
| `id`         | integer   | not null, primary key           |
| `title`      | string    | not null, indexed               |
| `artist_id`  | integer   | not null, indexed, foreign key  |
| `album_id`   | integer   | not null, indexed, foreign key  |
| `tracknum`   | integer   | not null,                       |
| `duration`   | integer   | not null, indexed, foreign key  |
| `created_at` | datetime  | not null                        |
| `updated_at` | datetime  | not null                        |
* `duration` is song length in seconds
* `album_id` references `albums`
* `artist_id` references `artists`
* index on `title`
* index on `artist_id`
* index on `album_id`
* `belongs_to song_artist`
* `belongs_to album`
* `belongs_to playlist`
* `has_one like` (bonus/stretch feature)
* `belongs_to queue` (bonus/stretch feature)


## `albums`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, indexed              |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `year`       | integer   | not null                       |
| `genre`      | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `artist_id` references `artists`
* index on `title`
* index on `artist_id`
* `belongs_to album_artist`
* `has_many tracks`


## `artists`
| column name  | data type | details                         |
|--------------|-----------|---------------------------------|
| `id`         | integer   | not null, primary key           |
| `name`       | string    | not null, indexed               |
| `album_id`   | integer   | not null, indexed, foreign key  |
| `track_id`   | integer   | not null, indexed, foreign key  |
| `created_at` | datetime  | not null                        |
| `updated_at` | datetime  | not null                        |
* `album_id` references `albums`
* `track_id` references `songs`


## `playlists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed, unique      |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`
* `belongs_to user`
* `has_many songs`


## `liked songs` (bonus/stretch feature)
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


## `queue` (bonus/stretch feature)
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `song_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `song_id` references `songs`
* index on `song_id`
* `has_many queued_songs`