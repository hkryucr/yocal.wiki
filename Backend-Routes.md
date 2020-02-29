# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature

* `GET /api/users/:id/` - return a user information and its associations including 1) all of the reviews that the user wrote, 2) saved businesses, 3) friends

* `POST /api/users` - sign up
* `PATCH /api/users/:id` - sign up
* `DELETE /api/users/:id` - remove an account

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
* `GET /api/businesses/:id` - returns single business including 1) hours, 2)categories, 3) reviews

* `POST /api/businesses` - creates a business
* `PATCH /api/businesses/:id` - edit a business
* `DELETE /api/businesses/:id` - remove a business

### `saved_businesses`
* `POST /api/saved_businesses` - return all business
* `DELETE /api/saved_businesses/:id` - remove a saved business

### `hours`
* `GET /api/hours` - return all hours information

### `categories`
* `GET /api/categories` - return all categories information

### `friends`
* `GET /api/friends` - return all friends information (user_id, friend_id)
* `POST /api/friends/:id` - create a friend  
* `DELETE /api/friends/:id` - remove a friend
 
### `reviews`
* `GET /api/reviews` - return all reviews 
* `POST /api/reviews/:id` - create a review
* `DELETE /api/reviews/:id` - delete a review 
* `PATCH /api/reviews/:id` - edit a review 





