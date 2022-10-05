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
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* a user will have one profile, but will be able to make posts and comments



## `friends`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `requester_id`     | integer   | not null, foreign key, indexed |
| `requestee_id`     | integer   | not null, foreign key, indexed |
| `accepted_request` | boolean   | not null, default false        |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* indexed on `requester_id`
* indexed on `requestee_id`
* `accepted_request` will keep track of accepted friend requests
* users `has_many :friends`

## `posts`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, foreign key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* indexed on `author_id`
* a user `has_many :posts`
* posts `belongs_to :user`

## `comments`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, foreign key, indexed |
| `post_id`     | integer   | not null, foreign key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* indexed on `author_id`
* indexed on `post_id`
* a user `has_many :comments`
* comments `belongs_to :post`
* comments `belongs_to :user`

## `likes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `liker_id`    | integer   | not null, foreign key, indexed |
| `post_id`     | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* indexed on `liker_id`
* indexed on `post_id`
* a user `has_many :likes`
* likes `belongs_to :post`
* likes `belongs_to :user`
