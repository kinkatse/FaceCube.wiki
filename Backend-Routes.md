# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users` - this is for searching for other users
* `GET /api/users/:user_id` - this is for searching for a specific user
* `POST /api/users` - this is for signing up
* `PATCH /api/users/:user_id` - this is for editing a user's information
## `session`
* `POST /api/session` - this is for logging in
* `DELETE /api/session` - this is for logging out
## `videos`
* `GET /api/videos` - this is for seeing videos
* `GET /api/videos/:video_id` - this is for showing the page of a single video
* `POST /api/videos` - this is for making a video
* `PATCH /api/videos/:video_id` - this is for editing a video
* `DELETE /api/videos/:video_id` - this is for deleting a video
## `comments`
* `GET /api/comments` - this is for seeing all comments of the post
* `POST /api/comments` - this is for making a comment
* `PATCH /api/comments/:comment_id` - this is for editing a comment
* `DELETE /api/comments/:comment_id` - this is for deleting a comment

## NOT UPDATED***

## `friendships`
* `GET /api/friends` - this is for seeing all of user's friends
* `POST /api/friends/:frienderId` - this is for creating a new friendship
* `DELETE /api/requests/:frienderId` - this is for deleting a friendship
## `friend_requests`
* `POST /api/requests` - this is for sending all friend requests
* `POST /api/requests/:requesterId` - this is for sending a single friend request
* `PATCH /api/requests/:requesterId` - this is for accepting a friend request
* `DELETE /api/requests/:requesterId` - this is for deleting a friend request
## `likes`
* `GET /api/likes` - this is for seeing all likes of the post/comment
* `POST /api/likes` - this is for liking a post/comment
* `DELETE /api/likes/:likeId` - this is for unliking a post/comment