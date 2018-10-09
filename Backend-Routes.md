# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* GET /api/users/:id - returns the user info
* POST /api/users - sign up

### `session`
* POST /api/session -sign in
* DELETE /api/session - sign out

### `posts`
* POST /api/posts - creates a post
* GET /api/posts - returns users feed

* GET /api/posts/:id - returns a post
* PATCH /api/posts/:id - edits a post
* DELETE /api/posts/:id - removes a post

### `comments`
* POST /api/posts/:post_id/comments - comment on a post
* PATCH /api/posts/:post_id/comments - edit comment
* DELETE /api/posts/:post_id/comments - delete comment

### `likes`
* POST /api/posts/:post_id/likes - like a post
* DELETE /api/posts/:post_id/likes - unlike a post

### `follows`
* POST /api/users/:id/follows - follow a user
* DELETE /api/users/:id/follows - unfollow a user