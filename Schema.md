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
| `audio_url`  | string | optional  | 
| `image_url`  | string | optional  | 
| `author_id`  | string | not null, indexed |
| `body` | string | optional | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |

author_id references user

## `notes` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `body`  | string | not null  |
| `user_id`  | string | not null, indexed  |
| `parent_note_id` | integer | optional | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |

user_id references user
parent_note_id references notes

## `likes` 
| column name  | data type | details  | 
| ------------- | ------------- | ------------- | 
| `id`   | integer  | not null, primary key |
| `liker_id`  | string | not null, indexed  |
| `postliked_id` | integer | not null | 
| `created_at`	  | datetime | not null |
| `updated_at`	  | datetime | not null |

liker_id references user

postliked_id references notes



