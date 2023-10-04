# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users/:id` - render a specific user which is usually for channel or studio page, both requires grabbing associated videos data
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit a user's information
## `session`
* `GET /api/session` - restore session
* `POST /api/session` - login
* `DELETE /api/session` - logout
## `videos`
* `GET /api/videos` - videos index
* `GET /api/videos/:id` - show page for single video & grab all associated comments & likes
* `POST /api/videos` - create a video
* `PATCH /api/videos/:id` - update a video
* `DELETE /api/videos/:id` - delete a video
## `comments`
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - update a comment
* `DELETE /api/comments/:id` - delete a comment

## NOT UPDATED***

## `search`
## `subscriptions`
* `GET /api/friends` - this is for seeing all of user's friends
* `POST /api/friends/:frienderId` - this is for creating a new friendship
* `DELETE /api/requests/:frienderId` - this is for deleting a friendship
## `playlists`
* `POST /api/requests` - this is for sending all friend requests
* `POST /api/requests/:requesterId` - this is for sending a single friend request
* `PATCH /api/requests/:requesterId` - this is for accepting a friend request
* `DELETE /api/requests/:requesterId` - this is for deleting a friend request
## `likes`
* `GET /api/likes` - this is for seeing all likes of the post/comment
* `POST /api/likes` - this is for liking a post/comment
* `DELETE /api/likes/:likeId` - this is for unliking a post/comment