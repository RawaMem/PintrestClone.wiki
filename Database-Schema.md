### `Database Schema`
![](https://media.discordapp.net/attachments/895061082589233163/896563670325264414/Pintrest_Clone_4.png?width=825&height=663)


## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| first_name     | string    | not null              |
| last_name      | string    | not null              |
| user_name      | string    | not null              |
| email          | string    | not null, unique      |
| hashed_password| string    | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

## `pins`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| title        | string    | not null, unique      |
| description  | string    | not null              |
| total_likes  | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 

## `pin_likes`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| pin_id       | integer   | not null, foreign key |
| notified     | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 
* `pin_id` references `pins` 

## `boards`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| title        | string    | not null, unique      |
| description  | string    | not null              |
| private      | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 

## `board_pins`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| board_id     | integer   | not null, foreign key |
| pin_id       | integer   | not null, foreign key |
| notified     | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `board_id` references `board` 
* `pin_id` references `pins` 

## `followers`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| follower_id  | integer   | not null, foreign key |
| notified     | boolean   | not null              |
| created at   | datetime  | not null              |
| updated_at   | datetime  | note null             |

* `follower_id` references `users` 
* `followed_id` references `users` 

## `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| pin_id       | integer   | not null, foreign key |
| content      | string    | not null              |
| notified     | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 
* `pin_id` references `pins` 

## `comment_likes`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| comment_id   | integer   | not null, foreign key |
| notified     | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 
* `comment_id` references `comments` 


