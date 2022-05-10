# API Routes
## Splash
Renders the Home page
* `GET /`

## Auth/Users
User can sign up, log in, or log in as demo

*  `GET /signup`
*  `POST /signup`
*  `GET /login`
* `POST /login`

## Posts
* `GET /posts` Fetches all the posts
* `GET /posts/:post_id` fetches details about a specific post
* `POST /posts` Adds a new post
* `PUT /posts/:post_id` Edits a post
* `DELETE /posts/:post_id` deletes a post


## Reviews
* `GET /reviews` Fetches all the reviews
* `GET /reviews/:reviews_id` fetches details about a specific review
* `POST /reviews` Adds a new review
* `PUT /reviews/:review_id` Edits a review
* `DELETE /reviews/:review_id` deletes a review
