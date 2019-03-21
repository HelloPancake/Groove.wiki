## `users` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `username`  | string | not null, indexed  |
| `email`  | string | not null, indexed, unique |
| `password_digest`  | string | not null|
| `session_token` | string | not null, indexed, unique | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |



## `posts` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `audio_url`  | string | not null  |
| `image_url`  | string | not null  |
| `author_id`  | string | not null, indexed |
| `body` | string | optional | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |


## `comments` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `body`  | string | not null  |
| `user_id`  | string | not null, indexed  |
| `parent_comment_id` | integer | optional | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |


## `likes` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `user_id`  | string | not null, indexed  |
| `post_id` | integer | not null | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |





