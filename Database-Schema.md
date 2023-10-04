# Postgres Database Schema

## `users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| firstname       | string    | not null                  |
| lastname        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| bio             | text      |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has_many :videos
* has_many :comments

## `videos`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| title       | string    | not null              |
| description | text      |                       |
| views       | integer   | not null              |
| category    | string    | not null              |
| tags (BONUS)| text      |                       |
| visibility (BONUS)| string      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* user_id references users
* index on user_id
* index on category
* index on tags
* belongs_to :author
* has_many :comments
* has_one_attached :thumbnail
* has_one_attached :video
* tags is array: true

## `comments`
| column_name       | data_type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| user_id           | integer   | not null, foreign_key |
| video_id          | integer   | not null, foreign_key |
| parent_comment_id | integer   | not null, foreign_key |
| body              | text      | not null              |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |

* user_id references users
* video_id references videos
* parent_comment_id references comments
* belongs_to :user
* belongs_to :video

## NOT UPDATED***

## `subscriptions`
| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| requesterId  | integer   | not null, foreign key |
| requestedId  | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* index on requesterId, unique: true
* index on requestedId, unique: true
* requesterId references users
* requestedId references users

## `playlists`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| frienderId  | integer   | not null, foreign key |
| friendedId  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on frienderId
* index on friendedId
* frienderId references users
* friendedId references users

## `likes`
| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign_key |
| likeableId    | integer   | not null, foreign_key |
| likeableType  | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* index on userId, unique: true
* index on likeableId, unique: true
* index on likeableType, unique: true
* userId references users
* likeableId references posts or comments
* likeableType references post or comment
* likeableId references posts or comments