##Routes##

Here is a list of all the HTTP routes of the PastaGag application:

|  Method  | Route | Description  | Request | Response
|---|---|---|---|---|
|  GET   | /users/ | list all users | search params | list of users  |
|  GET   | /users/:userId | show user with id :userId  | null | datas of the user with id :userId  |
|  PUT   | /users/:userId | update user with id :userId  | the user fields that should be updated | datas of the user with id :userId  |
|  GET | /posts/  | list all posts  | search params  | list of posts  |
| POST  | /posts/  | create a post  | datas of post to be created | datas of the post created  |

