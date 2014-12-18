##Schemas##

Here is a list of all the schemas used in the PastaGag application:

**User schema**
Represents an user.
* id (String)
* email (String)
* username (String)
* password (String)
* profile_picture (String) : a url string pointing to the profile picture of this user
* description (String)
* created_at (Date): the date at which this user created his account
* language (String): locale string (for now only en_US or fr_FR)

**Post schema**
Represents a content
* id (String)
* title (String)
* type (String) : "image" or "video"
* author_id (String): the id of the User that created this post
* created_at (Date): the date at which this post was created
* score: (Int): the score (upvotes + downvotes) of this post
* status (String): the status of this post : can be "ok" or "deleted"

**Vote schema**
Represents a vote for a content
* id (String)
