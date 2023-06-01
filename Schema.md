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
* `has_many queued songs`
* `has_many likings` (stretch feature), referencing songs through liked songs


## `songs`
| column name       | data type | details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, primary key           |
| `title`           | string    | not null, indexed               |
| `album_id`        | integer   | not null, indexed, foreign key  |
| `tracknum`        | integer   | not null                        |
| `duration`        | integer   | not null                        |
| `audio_url`       | string    | not null                        |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |
* `duration` is song length in seconds
* `album_id` references `albums`
* index on `title`
* index on `:album_id, :title, unique:true`
* `belongs_to album`
* `has_one album_artist` referencing `artists` through `album`
* `has_many collab_artists` referencing `artists` through `collab_artist`
* `has_many playlisted` referencing `playlisted`
* `has_many playlists` referencing `playlist` through `playlisted`
* `has_one like` (bonus/stretch feature)


## `albums`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, indexed              |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `year`       | integer   | not null                       |
| `genre`      | string    | not null                       |
| `photo_url`  | string    | indexed                        |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `artist_id` references `artists`
* index on `title`
* index on `[:artist_id, :title], unique: true`
* index on `photo_url`
* `belongs_to album_artist`, referencing `artists`
* `has_many tracks`, referencing `songs`

## `artists`
| column name  | data type | details                         |
|--------------|-----------|---------------------------------|
| `id`         | integer   | not null, primary key           |
| `name`       | string    | not null, indexed               |
| `photo_url`  | string    | indexed                         |
| `created_at` | datetime  | not null                        |
| `updated_at` | datetime  | not null                        |
* index on `name`
* index on `photo_url`
* `has_many albums`, referencing `albums`
* `has_many album_songs`, referencing `songs` through `album`

## `playlists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`
* index on `updated_at`
* `belongs_to user`
* `has_many `playlisted` referencing `playlisted`
* `has_many playlist_songs` referencing `songs` through `playlisted`


## `collabs`
This is a joins table to allow multiple collaboration artists to be associated with a song.
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `song_id`    | integer   | not null, foreign key |
| `artist_id`  | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* `song_id` references `Songs`
* `artist_id` references `Artists`
* index on `[:song_id, :artist_id], unique: true`
* `belongs_to collab` referencing `songs`
* `belongs_to collab_artist` referencing `artists`


## `playlisted`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* This is a joins table.
* `song_id` references `songs`
* `playlist_id` references `playlists`
* index on `[:song_id, :playlist_id], unique: false`
* `belongs_to song`
* `belongs_to playlist`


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


## `queued songs` (bonus/stretch feature)
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `song_id`   | integer   | not null, indexed, foreign key |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* This is a joins table.
* `song_id` references `songs`
* `user_id` references `users`
* index on `song_id`
* index on `user_id`
* `belongs_to song`
* `belongs_to user`