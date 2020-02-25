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


## Businesses


## hours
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


## business_hours
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| business_id | integer   | not null, indexed     |
| hours_id    | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on business_id, unique: true
* index on hours_id, unique: true

## categories
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null              |
| parent_category | string    | not null              |

## friends
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| friend_id   | integer   | not null, indexed     |

* index on user_id, unique: true
* index on friend_id, unique: true

