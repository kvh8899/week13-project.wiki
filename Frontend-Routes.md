# User-facing routes

## home

access home page
GET /

access login page
GET /login

submit form for login page
POST /login

create new account page
GET /login/newUser

submit form for new account page
POST /login/newUser

## story

view a story
GET /story/:id

edit a story
POST /story/:id

create a new story
POST /story/new

delete a story
POST /story/delete

## comments
get comments
GET /comments

create a comment
POST /comments/new

edit a comment
POST /comments/:id/edit

delete a comment
POST /comments/:id/delete



