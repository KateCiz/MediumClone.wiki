
# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* stories: { storyId: {storyId: int, title: string, content: string, image_url: string, created_at: string, Author: { id: int, firstName: string, lastName: string, profile_image_url: string}  }}
* }

## Home Page, After Logging In
* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* stories: { storyId: {storyId: int, title: string, content: string, image_url: string, created_at: string, Author: { id: int, firstName: string, lastName: string, profile_image_url: string}  }}
* }

## Single story page
* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* stories: { storyId: {storyId: int, title: string, content: string, image_url: string, created_at: string, Author: { id: int, firstName: string, lastName: string, profile_image_url: string}  }}
* }
}


