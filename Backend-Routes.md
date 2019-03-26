## Users
    * Get /api/users/:id user profile
    * Post /api/users  sign up a new user

## Session
    * POST /api/session sign in user

## Posts
    * GET /api/posts/:post_id returns specific post
    * POST /api/posts create post
    * PATCH /api/posts/:id edit post
    * DELETE /api/posts/:id deletes post

## Comments
    * GET /api/comments gets comments
    * POST /api/comments creates comments
    * PATCH /api/comments/:id edit comment
    * DELETE /api/comments/:id deletes comment

## likes
    * POST /api/posts/:note_id/likes  like a note
    * DELETE /api/posts/:note_id/likes  unlike a note

## follows
    *POST /api/posts/:user_id/likes like a user
    *DELETE /api/posts/:user_id/likes  unlike a user