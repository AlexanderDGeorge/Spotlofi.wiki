# Database Schema
## `users`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `username`         | string              | not null, indexed, unique |
| `email`            | string              | not null, indexed, unique |
| `password_digest`  | string              | not null |
| `session_token`    | string              | not null, indexed, unique |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |

## `playlists`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `user_id`          | integer             | not null, indexed, foreign key |
| `title`            | string              | not null, indexed, unique |
| `description`      | text                |  |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |
* `user_id` references users

## `songs`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `playlist_id`      | integer             | not null, indexed, foreign key |
| `user_id`          | integer             | not null, indexed, foreign key |
| `name`             | string              | not null, indexed, unique |
| `song_url`         | string              | not null |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |
* `user_id` references an artist(user)
* `playlist_id` references playlist