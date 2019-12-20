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

## `PlaylistSongs`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `song_id`          | integer             | not null, foreign key |
| `playlist_id`      | integer             | not null, foreign key |


## `playlists`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `user_id`          | integer             | not null, indexed, foreign key |
| `title`            | string              | not null, indexed |
| `description`      | text                |  |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |

## `songs`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `album_id`         | integer             | not null, indexed, foreign key |
| `title`            | string              | not null |
| `song_url`         | string              | not null |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |

## `albums`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `title`            | string              | not null, primary key |
| `artist_id`        | integer             | not null, indexed, foreign key |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |

## `artists`
| column name        | data type           | details  |
| ------------------ |:-------------------:|----------|
| `id`               | integer             | not null, primary key |
| `name`             | string              | not null, indexed, unique |
| `created_at`       | datetime            | not null |
| `updated_at`       | datetime            | not null |