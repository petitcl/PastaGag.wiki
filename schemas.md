##Schemas##

Here is a list of all the schemas used in the PastaGag application:

**User schema**
Represents an user.
* **id** (String)
* **email** (String)
* **username** (String)
* **password** (String)
* **profile_picture** (String) : a url string pointing to the profile picture of this user
* **description** (String)
* **created_at** (Date): the date at which this user created his account
* **updated_at** (Date): last edition date
* **language** (String): locale string (for now only en_US or fr_FR)

**Post schema**
Represents a content
* **id** (String)
* **title** (String)
* **type** (String) : "image" or "video"
* **author_id** (String): the id of the User that created this post
* **created_at** (Date): the date at which this post was created
* **updated_at** (Date): last edition date
* **score** (Int): the score (upvotes + downvotes) of this post
* **status** (String): the status of this post : can be "ok" or "deleted"

**Vote schema**
Represents a vote for a content
* **id** (String)
* **content_id** (String): the id of the voted content (can be a post or a comment)
* **content_type** (String): the type of content (can be "comment" or "post")
* **user_id** (String): the id of the user that made this vote
* **created_at** (Date): the date at which the user made this vote
* **updated_at** (Date): last edition date
* **amount** (Int): amount of vote (-1 if neg and +1 if pos)


**Comment schema**
Represents a comment
* **id** (String)
* **user_id** (String): the id of the user that made this comment
* **reply_to** (String): the id of the content this comment replies to (can be a comment or a post)
* **reply_to_content_type** (String): the type of content this comment replies to (can be "comment" or "post")
* **message** (String)
* **score** (Int): the score (upvotes + downvotes) of this comment
* **created_at** (Date): the date at which the user made this comment
* **updated_at** (Date): last edition date