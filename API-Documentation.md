
## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## /signup
* GET sign up page

* POST new user to database:

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false

Example Request Body:

```{
  "user": {
    "firsName": "Jacob",
    "lastName: "Sample",
    "email": "jake@jake.jake",
    "password": "jakejake"
  }
}
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## /login
* POST log in user - email + password
Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## /logout
* DELETE log out user
* Request
  * Method: DELETE
  * Headers: Content-Type: ?
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: ?
  * Body: 
    ```
     {
       "Message": "Success"
     }
    ```

## /me 
* GET current user basic info (AUTHENTICATION REQUIRED)

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: ?
  * Body:

    ```
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com"
    }
    ```

## /profiles/:userId
* GET an author profile (includes stories owned by a user)
* Require Authentication: False
* Request
  * Method: GET
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "imageUrl": "image.url",
    },
    "Stories": {
          "title": "title",
          "content": "this is sample content",
          "image_url": "/url/example",
          "created_at": "date string",   
    },
    "Following": {
          "numFollowing": 10,
          "numFollowers": 5,
    },
    
    ```

## /stories
* GET user feed
* Require Authentication: False
* Request
  * Method: GET
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
       "Stories": [{
          "id": 1,
          "title": "title",
          "content": "this is sample content",
          "image_url": "/url/example",
          "created_at": "date string",
          "Author": {
              "id": 1,
              "firstName": "name",
              "lastName": "last name",
              "profile_image_url": "image/url",
              },
       {
          "id": 1,
          "title": "title",
          "content": "this is sample content"
          "image_url": "/url/example",
          "created_at": "date string",
          "Author": {
              "id": 1,
              "firstName": "name",
              "lastName": "last name",
              "profile_image_url": "image/url",
              }   
         }   
    }]
    
    ```

* POST user story (AUTHENTICATION REQUIRED)
* Require Authentication: true
* Request
  * Method: POST
  * Body: 
     ```
        {}
      ```

## /stories/:storyId
* GET single story
* UPDATE story  (AUTHENTICATION REQUIRED)
* DELETE story  (AUTHENTICATION REQUIRED)

## /profiles/:userId/follows
* GET list of authors followed
* POST follow another user (AUTHENTICATION REQUIRED)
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