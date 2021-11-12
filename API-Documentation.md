# API Routes
## Follows
Add a follower to a user:
`POST /api/users/:id/followers`

Unfollow a user:
`DELETE /api/follows/:id`

## Likes (stories)
Adding a like to a story:
`POST /api/stories/:id/likes`

Adding a like to a comment:
`POST /api/comments/:id/likes`

Unlike a story or comment:
`DELETE /api/likes/:id`

