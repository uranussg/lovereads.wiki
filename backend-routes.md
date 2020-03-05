# Backend Routes
## HTML
* `GET /`  `StaticPagesController#root`
## API Endpoints
### users
* `POST /api/users`  sign up
* `GET /api/users/user_id/books`  return bookshelf
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### books 
* `GET /api/books` book index
* `GET /api/books/book_id` return book
### tags
* `GET /api/tags/tag_id`  return books by tag
* `POST /api/books/book_id/tags` create a tag
### writers
* `GET /api/writers/writer_id`  return writer
### status
* `POST /api/books/book_id/status` create status
* `DELETE /api/books/book_id/status` clear status
### rates
* `POST /api/books/book_id/rates` create rates
* `DELETE /api/books/book_id/rates` clear rates
### reveiws
* `GET /api/books/book_id/reviews` return reviews of a book
* `GET /api/books/book_id/reviews/reviews_id` return a review
* `POST /api/books/book_id/reviews` create review
* `DELETE /api/books/book_id/reviews/reviews_id` delete a review