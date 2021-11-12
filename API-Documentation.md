# API Routes

## Users

Log in the user
`POST /users/login`

Creating a new user
`POST /users/register`

## story
get all stories
`GET /stories`

get a specific story
`GET /stories/:id`

create a new story
`POST /stories`

edit a story
`PUT /stories/:id`

delete a story
`DELETE /stories/:id`

## comments
get all comments
`GET /comments`

create a comment
`POST /comments/new`

edit a comment
`PUT /comments/:id`

delete a comment
`DELETE /comments/:id`

## follows
 get followers of a user
`GET /users/:id/followers`

add a follower to a user
`POST /users/:id/followers`

delete a follower
`DELETE /follows/:id`

## Likes (stories)

get all likes of a story
`GET stories/:id/likes`

add a like to a story
`POST stories/:id/likes`

Dislike a story
`DELETE /likes/:id`

## Likes (comments)
get all likes of a comment
`GET comments/:id/likes`

add a like to a comment
`POST comments/:id/likes`

dislike a comment
`DELETE /likes/:id`
