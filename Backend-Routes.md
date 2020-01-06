Backend Routes

Users
* Get /api/users - used to get users reviews through search.
* Post /api/users - sign up

Session
* Post /api/session - sign in
* Delete /api/session -sign out

Books
* Get /api/book/show -displays a book

Shelves
* Get /api/shelf/index -shows all shelves
* Post /api/shelf/new -makes a new shelf form
* Patch /api/shelf/edit -allows user to edit shelf

Reviews
* Get /api/reviews/index -shows all books to review
* Post /api/reviews/new -make a new review
* Get /api/reviews/:id -show a review
* Patch /api/reviews/:id/edit -edit a review
