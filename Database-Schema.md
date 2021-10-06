### `Database Schema`
***

## `users`
-hashed password??
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| first_name   | string    | not null              |
| last_name    | string    | not null              |
| email        | string    | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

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
-should we include a dedicated id for board_pins?
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| board_id     | integer   | not null, foreign key |
| pin_id       | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `board_id` references `board` 
* `pin_id` references `pins` 

## `follows`
-should we include follow:id, follower_id, and followed id so we know who they're following and who's following them?
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| follower_id  | integer   | not null, foreign key |
| followed_id  | integer   | not null, foreign key |
| created at   | datetime  | not null              |
| updated_at   | datetime  | note null             |

* `follower_id` references `users` 
* `followed_id` references `users` 

## `comments`
- include pin_id to know which pin you commented on?
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| pin_id       | integer   | not null, foreign key |
| content      | varchar   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 
* `pin_id` references `pins` 

## `comment_likes`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| comment_id   | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `user_id` references `users` 
* `comment_id` references `comments` 


