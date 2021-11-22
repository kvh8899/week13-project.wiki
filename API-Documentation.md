# API Routes

## Comments

Delete a comment:
`DELETE /api/comments/:id`

## Follows
Add a follower to a user:
`POST /api/users/:id/followers`

Unfollow a user:
`DELETE /api/follows/:id`

## Likes
Adding a like to a story:
`POST /api/stories/:id/likes`

Adding a like to a comment:
`POST /api/comments/:id/likes`

Unlike comment:
`DELETE /api/comments/likes/:id`

Unlike story:
`DELETE /api/stories/likes/:id`

## Stories

Retrieve stories:
`GET /api/stories`

- Accepts an offset query parameter

Retrieve stories from people the logged in user follows:
`GET /api/stories/following`

- Accepts an offset query parameter
