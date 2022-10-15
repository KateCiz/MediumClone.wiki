## /signup
* GET sign up page
* POST new user to database

## /login
* POST log in user - email + password

## /logout
* DELETE log out user

## /me 
* GET current user basic info

## /profiles/<userId>
* GET an author profile (includes stories owned by a user)

## /stories
* GET user feed
* POST user story

## /stories/<storyId>
* GET single story
* UPDATE story 
* DELETE story

## /profiles/<userId>/follows
* GET list of authors followed
* POST follow another user
* UPDATE/DELETE unfollow another user

## /stories/<storyId>/likes
* POST like a story
* UPDATE/DELETE unlike a story

## /comments/<commentId>/likes
* POST like a comment
* UPDATE/DELETE unlike a comment

## /stories/<storyId>/comments
* GET comments on a story
* POST to comments on a story 

## /comments/<commentId>
* UPDATE comment
* POST a reply to a specific comment