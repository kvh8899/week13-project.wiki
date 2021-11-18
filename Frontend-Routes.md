## Home Page

This page displays all stories, as well as a navigation bar with login/signup or logout buttons. When the user is not logged in, a call to action is displayed.

*Note: As a bonus, consider adding pagination or infinite scrolling*

- `GET /`

## Login Page

This page displays a login form

- `GET /login`
- `POST /login`

## Sign Up Page

This page displays a signup form.

- `GET /signup`
- `POST /signup`

## Stories

### Story Page

This page displays a story, the number of likes, as well as any comments.

- `GET /stories/:storyId`

The author of the story can edit or delete the story from this page.

- `GET /stories/:storyId/edit`
- `POST /stories/:storyId/delete`

Logged in users can comment on the story from this page.

- `POST /stories/:storyId/comment`

Logged in users can delete their own comments on a story from this page.

- `POST /comments/:storyId/delete`

Logged in users can like the story or comments from this page.

- `POST /api/comments/:commentId/likes`
- `POST /api/stories/:storyId/likes`
- `DELETE /api/stories/likes/:likeId`

### Create Story Page

This page displays a form to create a story.

- `GET /stories/new`
- `POST /stories/new`

### Edit Story Page

This page displays a form to edit a story.

- `GET /stories/:storyId/edit`
- `POST /stories/:storyId/edit`

***

## Bonus Routes

### User Profile Page

This page displays details about a user, as well as all stories they have posted.

- `GET /users/:id`