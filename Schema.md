## `users`
| **Column Name**  | **Data Type** | **Details**                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `users` will have many `accounts`

## `account`
| **Column Name**      | **Data Type**   | **Details**                    |
|------------------|-------------|----------------------------------------|
| `id`             | integer     | not null, primary key                  |
| `user_id`        | integer     | not null, indexed, foreign key         |
| `account_name`   | string      | not null                               |
| `balance`        | integer     | not null                               |
| `positions`      | array       | not null                               |
| `trade_hist`     | array       | not null                               |
|`shorting_allowed`| boolean     | not null                               |
| `created_at`     | datetime    | not null                               |
| `updated_at`     | datetime    | not null                               |
* `user_id` references `users`
* index on `user_id, unique: true`
* belongs to `user`
* has many `positions`
* has many `trades`
* `positions` will have an array of `positions.id`
* `tradeHist` will have an array of `trades.id`
* for bonus of adding margin, `margin` will be added as a column as a data type `boolean` and will be `not null`

## `positions`
| **Column Name**   | **Data Type** | **Details**                    |
|---------------|-----------|----------------------------------------|
| ` id`         | integer   | not null, primary key                  |
| `acct_id`     | integer   | not null, indexed, foreign key         |
| `symbol`      | string    | not null                               |
| `shares`      | integer   | not null                               |
| `price`       | integer   | not null                               |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |
* belongs to `accounts`
* has_one `user` through `acct_id, source: user_id`
* index on `acc_id`

## `trades`
| **Column Name**   | **Data Type** | **Details**                    |
|---------------|-----------|----------------------------------------|
| ` id`         | integer   | not null, primary key                  |
| `acc_id`      | integer   | not null, indexed, foreign key         |
| `action`      | string    | not null                               |
| `ticker`      | string    | not null                               |
| `num_shares`  | integer   | not null                               |
| `fill_Price`  | integer   | not null                               |
| `total_Dr_Cr` | integer   | not null                               |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |
* belongs to `accounts`
* `acc_id` references `accounts`
* index on `acc_id, unique: true`
* `created_at` will log the day & time the user places a trade, will be logged as `date` in Sample State
* has_one `user` through `acc_id, source: user_id`