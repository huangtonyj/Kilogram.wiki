# Frontend Routes
Component hierarchy:
* `Root`
  * `App`
    * `Navbar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `Navbar` and `Footer`.
* `/`
  * `Splash`
* `/signin`
  * `SessionForm`
* `/signup`
  * `SignUpForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentIndex`
        * `CommentIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentIndex`
        * `CommentIndexItem`
* `/posts/new`
  * `PostForm`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostForm`
    
 

