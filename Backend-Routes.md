# HTML
* GET / StaticPagesController#root

# API Endpoints
## Users
* GET /api/users/:id - returns information and posts of a single user
* POST /api/users - sign up
* PATCH /api/users/:id - edit a user's information

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Posts
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edits a post
* DELETE /api/posts/:id - removes a post

## Likes
* POST /api/posts/:post_id/likes - likes a post
* DELETE /api/posts/:post_id/likes - unlikes a post
* POST /api/comments/:comment_id/likes - likes a comment
* DELETE /api/comments/:comment_id/likes - unlikes a comment

## Comments
* POST /api/posts/:post_id/comments - posts a comment
* PATCH /api/comments/:comment_id - edits a comment
* DELETE /api/comments/:comment_id - deletes a comment

## Friendships
* POST /api/friendships - sends a friend request
* DELETE /api/friendships/:friendship_id - deletes a friend
* PATCH /api/friendships/:friendship_id - edit friend request status