## /signup
* GET sign up page
* POST new user to database

Example Request Body:

```{
  "user": {
    "username": "Jacob",
    "email": "jake@jake.jake",
    "password": "jakejake"
  }
}
```

## /login
* POST log in user - email + password (AUTHENTIFICATION REQUIRED)

## /logout
* DELETE log out user

## /me 
* GET current user basic info (AUTHENTIFICATION REQUIRED)

## /profiles/:userId
* GET an author profile (includes stories owned by a user)

## /stories
* GET user feed
* POST user story (AUTHENTIFICATION REQUIRED)

## /stories/:storyId
* GET single story
* UPDATE story  (AUTHENTIFICATION REQUIRED)
* DELETE story  (AUTHENTIFICATION REQUIRED)

## /profiles/:userId/follows
* GET list of authors followed
* POST follow another user (AUTHENTIFICATION REQUIRED)
* UPDATE/DELETE unfollow another user (AUTHENTIFICATION REQUIRED)

## /stories/:storyId/likes
* POST like a story (AUTHENTIFICATION REQUIRED)
* UPDATE/DELETE unlike a story (AUTHENTIFICATION REQUIRED)

## /comments/:commentId/likes
* POST like a comment (AUTHENTIFICATION REQUIRED)
* UPDATE/DELETE unlike a comment (AUTHENTIFICATION REQUIRED)

## /stories/:storyId/comments
* GET comments on a story
* POST to comments on a story (AUTHENTIFICATION REQUIRED)

## /comments/:commentId
* UPDATE comment
* POST a reply to a specific comment
* DELETE comment