
Here is a list of all the HTTP routes of the PastaGag application:

## Account ##
|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
|  GET   | /account/ | show current logged user | null | datas of the current logged user   | no |
|  PUT   | /account/ | update current logged user | the user fields that should be updated | datas of the current logged user   | no |
|  DEL   | /account/ | delete current logged user | null | null   | no|

## Users ##

|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
|  GET   | /users/ | list all users | search params | list of users  | no|
|  GET   | /users/:user_id | show user with id :user_id  | null | datas of the user with id :user_id  | no|
|  PUT   | /users/:user_id | update user with id :user_id  | the user fields that should be updated | datas of the user with id :user_id  | no|
|  DEL | /users/:user_id   | delete the user with id :user_id | null  | null  | no|

## Posts ##

|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
|  GET | /posts/  | list all posts sorted by hotness | search params  | list of posts  | yes|
|  GET | /posts/hot  | list all posts sorted by hotness  | search params  | list of posts  | yes|
|  GET | /posts/new  | list all posts sorted by date (most recent first)  | search params  | list of posts  | yes|
|  GET | /posts/best  | list all posts sorted by votes (for all time)  | search params  | list of posts  | yes|
|  GET | /posts/best/ever  | list all posts sorted by votes (for all time) | search params  | list of posts  | yes|
|  GET | /posts/best/month  | list all posts sorted by votes (for current month) | search params  | list of posts  | yes|
|  GET | /posts/best/week  | list all posts  sorted by votes (for current week)| search params  | list of posts  | yes|
|  GET | /posts/best/day  | list all posts sorted by votes (for current day) | search params  | list of posts  | yes|
| POST  | /posts/  | create a post  | datas of post to be created | datas of the post created  | yes|
| GET  | /posts/:post_id  | show a post  | null | datas of the post with id :post_id | yes|
| PUT  | /posts/:post_id  | update a post  | the post fields that should be updated | datas of the post with id :post_id  | no|
|  DEL | /posts/:post_id   | delete the post with id :post_id | null  | null  | no|
| POST  | /posts/:post_id/votes/up  | upvote the post with id :post_id  | null | null  | yes|
| POST  | /posts/:post_id/votes/down  | downvote the post with id :post_id  | null | null  | yes|

## Comments ##

|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
| GET  | /posts/:post_id/comments  | list comments for post :post_id | search params | list of the comments for post :post_id  | no|
| GET  | /posts/:post_id/comments/:comment_id  | show comment :comment_id for post :post_id | null | comment :comment_id for post :post_id  | no|
| POST  | /posts/:post_id/comments/  | add a comment for the post :post_id  | datas of the comment to be created | datas of the comment created  | no|
| POST  | /posts/:post_id/comments/:comment_id/reply  | reply to the comment :comment_id for the post :post_id  | datas of the comment to be created | datas of the comment created  | no|
| PUT  | /posts/:post_id/comments/:comment_id  | update the comment :comment_id for the post :post_id | datas of the comment to be updated  | datas of the comment updated  | no|
| DEL  | /posts/:post_id/comments/:comment_id  | delete the comment :comment_id  | null | null  | no|

