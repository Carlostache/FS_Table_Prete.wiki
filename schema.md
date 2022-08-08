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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `phone_number, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many reviews`
* `has_many favorites`

## `restaurant` ##

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `owner_id` | integer | not null, foreign key |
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

