# Database Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `zipcode`         | string    | not null                  |
| `birthday`        | string    |                           |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `saved_businesses`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `business_id`| integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[:user_id, :business_id], unique: true`
* `user_id` references `users`
* `business_id` references `businesses`
 
## `businesses`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `business_name`        | string    | not null, indexed         |
| `url`                  | string    |                           |
| `coordinate_latitude`  | string    | not null, indexed         |
| `coordinate_longitude` | string    | not null, indexed         |
| `phone`                | string    | not null                  |
| `price`                | string    | not null                  |
| `rating`               | string    | not null                  |
| `img_url`              | string    | not null                  |
| `zipcode`              | string    | not null                  |
| `country`              | string    | not null                  |
| `state`                | string    | not null                  |
| `city`                 | string    | not null                  |
| `address1`             | string    | not null                  |
| `address2`             | string    |                           |
| `address3`             | string    |                           |
| `is_claimed`           | boolean   | not null                  |
| `is_closed`            | boolean   | not null                  |
| `owner_id`             | integer   | not null, foreign key     |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

* index on `business_name`
* index on `coordinate_latitude`
* index on `coordinate_longitude`
* `owner_id` references `users`

## `hours`
| column name    | data type | details                         |
|----------------|-----------|---------------------------------|
| `id`           | integer   | not null, primary key           |
| `is_overnight` | boolean   | not null                        |
| `start`        | string    | not null                        |
| `end`          | string    | not null                        |
| `day`          | integer   | not null                        |
| `hours_type`   | string    | not null                        |
| `business_id`  | integer   | not null, indexed, foreign key  |
| `created_at`   | datetime  | not null                        |
| `updated_at`   | datetime  | not null                        |

* index on `business_id`
* `business_id` references `businesses`

## `categories`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

## `categorizing`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `business_id`     | integer   | not null, indexed, foreign key |
| `category_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `[:category_id, :business_id], unique: true`
* `business_id` references `businesses`
* `category_id` references `categories`

## `friends`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------| 
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `friend_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `[:user_id, :friend_id], unique: true`
* `user_id` references `users`
* `friend_id` references 'users'

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key |
| `rating`      | string    | not null                       |
| `photo_url`   | string    |                                |
| `text`        | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `[:user_id, :business_id], unique: true`
* `user_id` references `users`
* `business_id` references `businesses`
