# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `GET /api/users/:user_id/` - return a user information and its associations including 1) all of the reviews that the user wrote, 2) saved businesses, 3) 

* `POST /api/users` - sign up

###`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
* `GET /api/businesses/:id` - returns single business
* `POST /api/businesses` - creates a business
* `PATCH /api/businesses/:id` - edit a business
* `DELETE /api/businesses/:id` - remove a business

### `saved_businesses`
* `POST /api/users/:user_id/saved_businesses` - save a business
* `DELETE /api/users/:user_id/saved_businesses` - remove a saved business

### `hours`
* `GET /api/businesses/:business_id/hours` - return hours for a business

### `categories`
* `GET /api/businesses/:business_id/categories` - return categories for a business

### `friends`
* `GET /api/users/:user_id/friends` - return friends for a user
* `POST /api/users/:user_id/friends` - create a friend for a user
* `DELETE /api/users/:user_id/friends` - remove a friend from the user's friends

### `reviews`

* `GET /api/businesses/:business_id/reviews` - return all reviews for a business

* `GET /api/users/:user_id/reviews`

* `POST /api/users/:user_id/reviews` - write a review on a business
* `DELETE /api/users/:user_id/reviews` - delete a review on a business
* `PATCH /api/users/:user_id/reviews` - edit a review on a business





