# Frontend Routes

## Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`

* `/`
  * `BookNavIndex`
    * `BookIndex`
      * `BookIndexItem`
  * `TagIndex`
    * `TagIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/books/:bookId`
  * `BookDetail`
    * `Rate`
      * `RateFrom`
    * `Status`
      * `StatusFrom`
    * `LikeButton`
  * `TagIndex`
  * `ReviewIndex`
    * `ReviewIndexItem`
      * `LikeButton`
* `/books/:bookId/reviews/:reviewId`
  * `ReviewDetail`
    * `RateForm`
  * `CommentIndex`
    * `CommentIndexItem`
  * `CommentForm`
* `/books/:bookId/reviews/new`
  * `ReviewForm`
* `/bookshelf`
  * `StatusTagIndex`
    * `BookIndex`
      * `BookIndexItem`
* `/writers/:writerId`
  * `WriterDetail`
    * `BookIndex`
      * `BookIndexItem`
