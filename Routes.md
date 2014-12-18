
Here is a list of all the HTTP routes of the PastaGag application:

## Account ##
|  Method  | Route | Description  | Request | Response
|---|---|---|---|---|
|  GET   | /account/ | show current logged user | null | datas of the current logged user   |
|  PUT   | /account/ | update current logged user | the user fields that should be updated | datas of the current logged user   |
|  DEL   | /account/ | delete current logged user | null | null   |

## Users ##

|  Method  | Route | Description  | Request | Response
|---|---|---|---|---|
|  GET   | /users/ | list all users | search params | list of users  |
|  GET   | /users/:user_id | show user with id :user_id  | null | datas of the user with id :user_id  |
|  PUT   | /users/:user_id | update user with id :user_id  | the user fields that should be updated | datas of the user with id :user_id  |
|  DEL | /users/:user_id   | delete the user with id :user_id | null  | null  |

## Posts ##

|  Method  | Route | Description  | Request | Response
|---|---|---|---|---|
|  GET | /posts/  | list all posts  | search params  | list of posts  |
| POST  | /posts/  | create a post  | datas of post to be created | datas of the post created  |
| GET  | /posts/:post_id  | show a post  | null | datas of the post with id :post_id |
| PUT  | /posts/:post_id  | update a post  | the post fields that should be updated | datas of the post with id :post_id  |
|  DEL | /posts/:post_id   | delete the post with id :post_id | null  | null  |
| POST  | /posts/:post_id/votes/up  | upvote the post with id :post_id  | null | null  |
| POST  | /posts/:post_id/votes/down  | downvote the post with id :post_id  | null | null  |

## Comments ##

|  Method  | Route | Description  | Request | Response
|---|---|---|---|---|
| GET  | /posts/:post_id/comments  | list comments for post :post_id | search params | list of the comments for post :post_id  |
| GET  | /posts/:post_id/comments/:comment_id  | show comment :comment_id for post :post_id | null | comment :comment_id for post :post_id  |
| POST  | /posts/:post_id/comments/  | add a comment for the post :post_id  | datas of the comment to be created | datas of the comment created  |
| POST  | /posts/:post_id/comments/:comment_id/reply  | reply to the comment :comment_id for the post :post_id  | datas of the comment to be created | datas of the comment created  |
| PUT  | /posts/:post_id/comments/:comment_id  | update the comment :comment_id for the post :post_id | datas of the comment to be updated  | datas of the comment updated  |
| DEL  | /posts/:post_id/comments/:comment_id  | delete the comment :comment_id  | null | null  |

