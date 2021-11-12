# API Routes
## Follows
Add a follower to a user:
`POST /api/users/:id/followers`

Unfollow a user:
`DELETE /api/follows/:id`

## Likes (stories)
Adding a like to a story:
`POST /api/stories/:id/likes`

Unlike a story:
`DELETE /api/likes/:id`

## Likes (comments)
Adding a like to a comment:
`POST /api/comments/:id/likes`

Unlike a comment:
`DELETE /api/likes/:id`
