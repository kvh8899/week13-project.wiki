# API Routes

# User-facing routes

## home

submit form for login page (login a user)
POST /users/login

submit form for new account page
POST /users/register

## story
get all stories
GET /stories

get a specific story
GET /stories/:id

edit a story
PUT /stories/:id

create a new story
POST /stories/new

delete a story
DELETE /stories/:id

## comments
get all comments
GET /comments


create a comment
POST /comments/new

edit a comment
PUT /comments/:id

delete a comment
DELETE /comments/:id

## follows
 get followers of a user
GET /users/:id/followers

add a follower to a user
POST /users/:id/followers

delete a follower
DELETE /follows/:id

## Likes (stories)

get all likes of a story
GET story/:id/likes

add a like to a story
POST story/:id/likes

Dislike a story
DELETE /likes/:id

## Likes (comments)
get all likes of a comment
GET comment/:id/likes

add a like to a comment
POST comment/:id/likes

dislike a comment
DELETE /likes/:id
