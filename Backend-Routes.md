# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* GET /api/users - returns the user information
* POST /api/users - sign up

### `session`
* POST /api/session -sign in
* DELETE /api/session - sign out

### `posts`
* POST /api/posts - creates a post
* GET /api/posts - returns users feed
* GET /api/posts/:id - returns post