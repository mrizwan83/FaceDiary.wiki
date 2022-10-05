# Backend Routes
## HTML
* `GET /` StaticPagesController#root

## API Endpoints
Users 
* `POST /api/users` create new user
* `GET /api/users` get all users
* `GET /api/users/:id` show page for user
* `PATCH /api/users/:id` update user
* `DELETE /api/users/:id` delete user

Session
* `POST /api/session` to login user and create session
* `DELETE /api/session` to logout user and delete session

Comments
* `POST /api/comments` create a comment 
* `GET /api/comments/:id` get specific comment
* `PATCH /api/comments/:id` update a comment
* `GET /api/comments` get all comments
* `DELETE /api/comments/:id` delete a comment

Posts
* `POST /api/posts` create a post
* `GET /api/posts/:id` get a post
* `GET /api/posts` get all posts
* `PATCH /api/posts/:id` update a post
* `DELETE /api/post/:id` delete a post

Friends
* `POST /api/friends` create a friend request
* `GET /api/friends/:id` get a friend
* `GET /api/friends` get all friends
* `PATCH /api/friends/:id` update a friend
* `DELETE /api/friends/:id` delete a friend request/friend

Likes
* `POST /api/likes` create a like 
* `GET /api/likes` get all likes
* `DELETE /api/likes/:id` delete a like