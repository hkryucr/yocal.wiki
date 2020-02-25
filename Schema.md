# Database Schema
## Users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| username          | string    | not null, indexed, unique |
| email             | string    | not null, indexed, unique |
| password_digest   | string    | not null                  |
| zipcode           | string    | not null                  |
| birthday          | datetime  |                           |
| friend_id         | integer   |                           |
| saved_business_id | integer   |                           |
| review_id         | integer   |                           |
| session_token     | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Saved_businesses
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| business_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on user_id
* index on business_id
 
## Businesses
| column name          | data type | details                   |
|----------------------|-----------|---------------------------|
| id                   | integer   | not null, primary key     |
| business_name        | string    | not null, indexed         |
| url                  | string    |                           |
| coordinate_latitude  | string    | not null, indexed         |
| coordinate_longitude | string    | not null, indexed         |
| phone                | string    | not null                  |
| price                | string    | not null                  |
| rating               | string    | not null                  |
| img_url              | string    | not null                  |
| zipcode              | string    | not null                  |
| country              | string    | not null                  |
| state                | string    | not null                  |
| city                 | string    | not null                  |
| address1             | string    | not null                  |
| address2             | string    |                           |
| address3             | string    |                           |
| is_claimed           | string    | not null                  |
| is_closed            | string    | not null                  |
| hoursday_id          | integer   | not null                  |
| review_id            | integer   | not null                  |
| category_id          | integer   | not null                  |
| created_at           | datetime  | not null                  |
| updated_at           | datetime  | not null                  |

* index on business_name
* index on coordinate_latitude
* index on coordinate_longitude

## Hours
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| is_overnight | string    | not null              |
| start        | string    | not null              |
| end          | string    | not null              |
| day          | integer   | not null              |
| hours_type   | string    | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |


## Business_hours
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| business_id | integer   | not null, indexed     |
| hours_id    | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on business_id 
* index on hours_id 

## Categories
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null              |
| parent_category | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Friends
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| friend_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on user_id 
* index on friend_id 

## Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| business_id | integer   | not null, indexed     |
| rating      | string    | not null              |
| photo       | string    |                       |
| text        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on user_id 
* index on business_id
