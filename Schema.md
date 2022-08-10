# Postgres Database Schema #


## `users` ##

| column name  | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `phone_number` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `location` | string | not null |
| `owner` | boolean | default: `false` |
| `event_booker` | boolean | default: `false` |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `phone_number, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many reviews`
* `has_many saved_restaurants`

## `restaurant` ##

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `owner_id` | integer | not null, indexed, foreign key |
| `description` | text | not null |
| `pricing` | integer | not null |
| `dining_style` | string | not null |
| `cuisine_type` | string | not null |
| `business_hours` | string | not null |
| `phone_number` | string | not null |
| `website` | string | not null |
| `payment_options` | string | not null |
| `dress_code` | string | not null |
| `location` | string | not null |
| `neighborhood` | string | not null |
| `parking_details` | string | not null |
| `extra_info` | string | not null |
| `created_at` | datetime | not null |
| `updated_at`| datetime | not null |

* index on `name`
* index on `owner_id`
* `has_many reviews`
* `has_many reviewers`
* `has_many reservations`

## `reservations` ##

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `date` | datetime | not null |
| `time` | datetime | not null |
| `group_size` | integer | not null |
| `user_phone` | string | not null |
| `user_id` | integer | not null, foreign key |
| `restaurant_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at`| datetime | not null |

* index on `restaurant_id`
* index on `user_id`
* `belongs_to user`
* `belongs_to restaurant`

## `reviews` ##

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `overall_rating` | integer | not null |
| `food_rating` | integer | not null |
| `service_rating` | integer | not null |
| `ambiance_rating` | integer | not null |
| `user_id` | integer | not null, foreign key |
| `restaurant_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at`| datetime | not null |

* index on `restaurant_id`
* index on `user_id`
* `belongs_to user`
* `belongs_to restaurant`

## `saved` ##

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, primary key |
| `user_id` | integer | not null, primary key |

* index on `restaruant_id`
* index on `user_id`
* `belongs_to user`
* `belongs_to restaurant`
* this is a joins table
