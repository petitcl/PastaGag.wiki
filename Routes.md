
Here is a list of all the HTTP routes of the PastaGag application:

Every response you will get from the server will have the folowing structure:

```json
{
  "metadata": {
    "success": true, //or false if there is an error
    "error": null, //or a string if there is an error
    "statusCode": 200 //the HTTP status code of your request
  },
  "data": {
     //here are the actual data you requested
  }
}
```

Note that if for example you request a list of users, the data field will contain a "users" field containing the actual array of users. So the resulting response object will probably look like this:

```json
{
  "metadata": {
    "success": true,
    "error": null,
    "statusCode": 200
  },
  "data": {
     "users": [
       {
          "_id": "456fe4645d645f4df6a454",
          "title": "he buys two spare droids, what happends next is incredible!",
       },
       {
          "_id": "456fe4645d645d54f6a123",
          "title": "Watch this adorable little puppy die in fire",
       },
      //...
     ]
  }
}
```

## Account ##
|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
|  POST   | /signup/ | signup and login | datas of the user to be created |null | no |
|  POST   | /login/ | login | username and password | null | no |
|  POST   | /logout/ | logout | null | null | no |
|  GET   | /account/ | show current logged user | null | datas of the current logged user   | no |
|  PUT   | /account/ | update current logged user | the user fields that should be updated | datas of the current logged user   | no |
|  DEL   | /account/ | delete current logged user | null | null   | no|

## Users ##

|  Method  | Route | Description  | Request | Response | Implemented
|---|---|---|---|---|---|
|  GET   | /users/ | list all users | search params | list of users  | yes|
|  GET   | /users/:user_id | show user with id :user_id  | null | datas of the user with id :user_id  | no|
|  PUT   | /users/:user_id | update user with id :user_id  | the user fields that should be updated | datas of the user with id :user_id  | no|
|  DEL | /users/:user_id   | delete the user with id :user_id | null  | null  | no|


When you query for a list of posts, you have to do a GET request on on of the /posts/* route. Currently, these routes support only one parameter: the **page** parameter. Every page is 20 posts.

Example:

GET on /posts/ will return posts from 0 to 20

GET on /posts/?page=2 will return posts from 20 to 40

GET on /posts/?page=3 will return posts from 40 to 60

//etc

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
| POST  | /posts/:post_id/comments/  | add a comment for the post :post_id  | datas of the comment to be created | datas of the comment created  | yes |
| POST  | /posts/:post_id/comments/:comment_id/reply  | reply to the comment :comment_id for the post :post_id  | datas of the comment to be created | datas of the comment created  | yes |
| PUT  | /posts/:post_id/comments/:comment_id  | update the comment :comment_id for the post :post_id | datas of the comment to be updated  | datas of the comment updated  | no|
| DEL  | /posts/:post_id/comments/:comment_id  | delete the comment :comment_id  | null | null  | no|
| POST  | /posts/:post_id/comments/:comment_id/votes/up  | upvote the comment :comment_id for the post :post_id  | null | null | no | 
| POST  | /posts/:post_id/comments/:comment_id/votes/down  | downvote the comment :comment_id for the post :post_id  | null | null | no | 
