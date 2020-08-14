# Slack Clone Database Schema
## `users`
| column name       | data type | details                   |
|:----------------- |:--------- |:------------------------- |
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `full_name`       | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `full_name`
* index on `session_token, unique: true`

## `messages`
| column name       | data type | details                        |
|:----------------- |:--------- |:------------------------------ |
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null                       |
| `author_id`       | integer   | not null, indexed, foreign_key |
| `channel_id`      | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`

## `channels`
| column name       | data type | details                        |
|:----------------- |:--------- |:------------------------------ |
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* index on `name, unique: true`

## `memberships`
| column name       | data type | details                        |
|:----------------- |:--------- |:------------------------------ |
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `channel_id`      | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `channel_id` references `channels`
* index on `[:user_id, :channel_id] unique: true`