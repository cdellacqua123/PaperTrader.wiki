## `users`
| Column Name      | Data Type | Details                   |
|------------------|-----------|---------------------------|
| `user_id`        | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* user will have many accounts

## `account`
| Column Name      | Data Type   | Details                                |
|------------------|-------------|----------------------------------------|
| `account_id`     | integer     | not null, primary key                  |
| `user_id`        | integer     | not null, indexed, unique, foreign key |
| `account_name`   | string      | not null                               |
| `balance`        | integer     | not null                               |
| `margin_allowed` | boolean     | not null                               |
| `positions`      | object/hash | not null                               |
| `margin_allowed` | boolean     | not null                               |
|`shorting_allowed`| boolean     | not null                               |
| `created_at`     | datetime    | not null                               |
| `updated_at`     | datetime    | not null                               |
* `user_id` references `users`
* index on `user_id`, unique: true
* belongs to user
* has one trade_history

## `trade_history`
| Column Name   | Data Type | Details                                |
|---------------|-----------|----------------------------------------|
| history_id    | integer   | not null, primary key                  |
| acc_id        | integer   | not null, indexed, unique, foreign key |
| ticker        | string    | not null                               |
| company name  | string    | not null                               |
| num_of_shares | integer   | not null                               |
| fill_price    | integer   | not null                               |
| total_dr_cr   | integer   | not null                               |
| created_at    | datetime  | not null                               |
| updated_at    | datetime  | not null                               |
* `acc_id` references `accounts`
* index on `acc_id`, unique: true
* has_one `user` through `acc_id`, source: `user_id`
