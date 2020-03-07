# Database Schema
## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| create_at       | datetime  | not null                  |
| update_at       | datetime  | not null                  |
## Books
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| writer_id   | integer   | not null, indexed, foreign key |
| description | string    | not null                       |
| isbn        | bigint    | not null, unique               |
| language    | string    |                                |
| pulished_at | datetime  |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Writers
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| born        | string    |                        |
| description | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Bookshelves
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Reviews
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| rating      | integer   | not null                       |
| title       | string    |                                |
| body        | string    |                                |
| user_id     | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Likings
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| likeable    | reference | not null, indexed, polymorphic |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Taggings
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| book_id     | integer   | not null, indexed, foreign key |
| tag_id      | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
## Tags
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
## Comments
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| likeable    | reference | not null, indexed, polymorphic |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
## followings
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, indexed, foreign key |
| followed_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
