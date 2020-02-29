# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature

* `GET /api/users/:id/` - returns a user information and its associations including 1) all of the reviews that the user wrote, 2) saved businesses, 3) friends

* `POST /api/users` - signs up
* `PATCH /api/users/:id` - edit a user's information
* `DELETE /api/users/:id` - remove an account

### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out

### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
* `GET /api/businesses/:id` - returns single business including 1) hours, 2)categories, 3) reviews

* `POST /api/businesses` - creates a business
* `PATCH /api/businesses/:id` - edits a business
* `DELETE /api/businesses/:id` - removes a business

### `saved_businesses`
* `POST /api/saved_businesses` - returns all business
* `DELETE /api/saved_businesses/:id` - removes a saved business

### `hours`
* `GET /api/hours` - returns all hours information

### `categories`
* `GET /api/categories` - returns all categories information

### `friends`
* `GET /api/friends` - returns all friends information (user_id, friend_id)
* `POST /api/friends/:id` - creates a friend  
* `DELETE /api/friends/:id` - removes a friend
 
### `reviews`
* `GET /api/reviews` - returns all reviews 
* `POST /api/reviews/:id` - creates a review
* `DELETE /api/reviews/:id` - deletes a review 
* `PATCH /api/reviews/:id` - edits a review 



