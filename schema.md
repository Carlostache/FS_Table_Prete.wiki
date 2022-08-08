# Postgres Database Schema #


## `users` ##

| column name  | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `phone_number` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `location` | string | not null |
| `owner` | boolean | default: `false` |
| `event_booker | boolean | default" `false` |

