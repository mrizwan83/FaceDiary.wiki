# Postgres Database Schema

## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| name            | string    | not null                  |
| gender          | string    | not null                  |
| birthday        | date      | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* indexed on email, unique: true
* indexed on session_token, unique: true
* a user has many likes and friends but only has one profile

##
