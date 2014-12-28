Here is a list of all the schemas used in the PastaGag application:

## User schema ##
Represents an user.
* **_id** (String)
* **email** (String)
* **username** (String)
* **password** (String)
* **profile_picture** (String) : a url string pointing to the profile picture of this user
* **description** (String)
* **created_at** (Date): the date at which this user created his account
* **updated_at** (Date): last edition date
* **language** (String): locale string (for now only en_US or fr_FR)

## Post schema ##
Represents a content
* **_id** (String)
* **title** (String)
* **content** (String) : the actual content of the post (an url to an image or a video)
* **content_type** (String) : "image" or "video"
* **author** (Object): {
  * **_id** (String): the id of the User that created this post
  * **username** (String): the username of the User that created this post
}
* **author_id** (String): the id of the User that created this post
* **created_at** (Date): the date at which this post was created
* **updated_at** (Date): last edition date
* **votes** (Object): {
  * **score** (Object): {
    * **up** (Number): the number of users that upvoted this post
    * **down** (Number): the number of users that downvoted this post
    * **total** (Number): the sum of downvotes + upvotes
  }
  * **hotness** (Float): the hotness of this post (used to sort in "hot" mode)
  * **ups** (String[]): the list of user ids that upvoted this post
  * **downs** (String[]): the list of user ids that downvoted this post
}
* **comments** (Comment[]): {
   * **author** (Object): {
     * **_id** (String): the id of the user that made this comment
     * **username** (String): the username of the user that made this comment
   }
   * **message** (String)
   * **votes** (Object): {
     * **score** (Object): {
         * **up** (Number): the number of users that upvoted this post
         * **down** (Number): the number of users that downvoted this post
         * **total** (Number): the sum of downvotes + upvotes
       }
     * **hotness** (Float): the hotness of this post (used to sort in "hot" mode)
     * **ups** (String[]): the list of user ids that upvoted this post
     * **downs** (String[]): the list of user ids that downvoted this post }
   * **replies** (Comment[]): the comments that replied to this comment
   * **created_at** (Date): the date at which the user made this comment
   * **updated_at** (Date): last edition date }
* **status** (String): the status of this post : can be "ok" or "deleted"
