# `Users`

|  column name    | data type |  details                  |
|-----------------|-----------|---------------------------|
|`id`             | bigint    | not null, primary key     |
|`username`       | string    | not null, indexed, unique |
|`email`          | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at `   | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many playlists`
- `has_many likes`

# `playlists`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`      | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `author_id` references `users`
- index on `author_id`
- `belongs_to author`

# `playlist_songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `playlist_id` references `playlists`
- index on `[:playlist_id, :user_id], unique: true`
- `belongs_to playlist`
- `belongs_to user`

# `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `song_id`   | bigint    | not null, indexed, foreign key |
| `artist_id`   | bigint    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `song_id` references `songs`
- `artist_id` references `artists`
- index on `[:artist_id, :song_id], unique: true`
- `belongs_to artist`

# `albums`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `artist_id`   | bigint  | not null, indexed, foreign key |
| `album_id`   | bigint  | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `album_id` references `albums`
- `artist_id` references `artists`
- index on `[:artist_id, :album_id], unique: true`
- `belongs_to artist`

# `artists`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `artist_id`   | bigint    | not null, indexed, foreign key |
| `album_id`    | bigint   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `album_id` references `albums`
- `artist_id` references `artists`
- index on `[:artist_id, :album_id], unique: true`
- `has_many songs`
- `has_many albums`