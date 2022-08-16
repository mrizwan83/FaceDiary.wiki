# Postgres Database Schema

## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `email`          | string    | not null, unique, indexed |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, unique, indexed |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `gender`         | string    | not null                  |
| `bio`            | text      | not null                  |
| `birthday`       | date      | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* `indexed on email, unique: true`
* `indexed on session_token, unique: true`
* `a user has many likes and friends but only has one profile`



## `friends`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `requester_id`     | integer   | not null, foreign key, indexed |
| `requestee_id`     | integer   | not null, foreign key, indexed |
| `accepted_request` | boolean   | not null, default false        |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* `requester_id (the user requesting friend request) will be indexed and serve as a foreign key`
* `requestee_id (the friend the user wants to 'friend') will be indexed and serve as a foreign key`
* `accepted_request will keep track of accepted friend requests`
* `users can have multiple friends`

## `posts`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, foreign key, indexed |
| `wall_id`     | integer   | not null, foreign key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `author_id and wall_id will be indexed`
* `users can make multiple posts`

##
## `comments`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, foreign key, indexed |
| `post_id`     | integer   | not null, foreign key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `author_id and post_id will be indexed`
* `users can make multiple comments`
* `comments belong to post`
