# HTML
* GET / StaticPagesController#root

# API Endpoints
## Users
* GET /api/users/:id - returns information and posts of a single user
* POST /api/users - sign up

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Posts
* GET /api/posts/:id - returns a post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edits a post
* DELETE /api/posts/:id - removes a post

## Likes
* POST /api/posts/:post_id/likes - likes a post
* DELETE /api/posts/:post_id/likes - unlikes a post

## Comments
* POST /api/posts/:post_id/comments - posts a comment
* PATCH /api/posts/:post_id/comments/:id - edits a comment
* DELETE /api/posts/:post_id/comments - deletes a comment