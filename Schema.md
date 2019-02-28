# DB Schema
## `users`

| **name**          |**data type**| **details**               |
|-------------------|-------------|---------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null                  |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

* index `username, unique: true`  
* index `session_token, unique: true`

## `boards`  

| **name**        |**data type**| **details**                    |
|-----------------|-------------|--------------------------------|
| `id`            | integer     | not null, primary key          |
| `title`         | string      | not null                       |
| `author_id`     | integer     | not null, indexed, foreign key |
| `created_at`    | datetime    | not null                       |
| `updated_at`    | datetime    | not null                       |

* `author_id` references `users`  
* index `author_id`

## `pins`  

| **name**        |**data type**| **details**           |
|-----------------|-------------|-----------------------|
| `id`            | integer     | not null, primary key |
| `author_id`     | integer     | not null, foreign key |
| `title`         | string      |                       |
| `link_url`      | string      |                       |
| `created_at`    | datetime    | not null              |
| `updated_at`    | datetime    | not null              |

* `author_id` references `users`  
* index `author_id`

## `pinned_boards`  

| **name**     |**data type**| **details**                    |
|--------------|-------------|--------------------------------|
| `id`         | integer     | not null, primary key          |
| `board_id`   | integer     | not null, indexed, foreign key |
| `pin_id`     | integer     | not null, indexed, foreign key |
| `created_at` | datetime    | not null                       |
| `updated_at` | datetime    | not null                       |

* `board_id` references `boards`  
* `pin_id` references `pins`  
* index `[:pin_id, :board_id], unique: true`  
* index `:board_id, unique: true`

## `follows`  

| **name**      |**data type**| **details**               |
|---------------|-------------|---------------------------|
| `id`          | integer     | not null, primary key     |
| `follower_id` | integer     | not null, foreign key     |
| `followed_id` | integer     | not null, foreign key     |
| `created_at`  | datetime    | not null                  |
| `updated_at`  | datetime    | not null                  |

* `follower_id` references `users`  
* `followed_id` references `users`  
* index `[:follower_id, :followed_id], unique: true`   

## `likes`  

| **name**        |**data type**| **details**                    |
|-----------------|-------------|--------------------------------|
| `id`            | integer     | not null, primary key          |
| `user_id`       | integer     | not null, indexed, foreign key |
| `pin_id`        | integer     | not null, indexed, foreign key |
| `created_at`    | datetime    | not null                       |
| `updated_at`    | datetime    | not null                       |

* `user_id` references `users`  
* `pin_id` references `pins`  
* index `[:pin_id, :user_id], unique: true`  
* index `:user_id, unique: true`