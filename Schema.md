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
| **Column Name**      | **Data Type**   | **Details**                                |
|------------------|-------------|----------------------------------------|
| `id`             | integer     | not null, primary key                  |
| `user_id`        | integer     | not null, indexed, unique, foreign key |
| `account_name`   | string      | not null                               |
| `balance`        | integer     | not null                               |
| `positions`      | object/hash | not null                               |
|`shorting_allowed`| boolean     | not null                               |
| `created_at`     | datetime    | not null                               |
| `updated_at`     | datetime    | not null                               |
* `user_id` references `users`
* index on `user_id, unique: true`
* belongs to `user`
* has one `trade_history`
* for bonus of adding margin, `margin` will be added as a column as a data type `boolean` and will be `not null`

## `trade_history`
| **Column Name**   | **Data Type** | **Details**                                |
|---------------|-----------|----------------------------------------|
| ` id`         | integer   | not null, primary key                  |
| `acc_id`      | integer   | not null, indexed, unique, foreign key |
| `trades`      | object | not null                               |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |
* `acc_id` references `accounts`
* index on `acc_id, unique: true`
* `trades` will be an object with a key of the ticker symbol of the stock that was traded & the value will be an array of details of the trade (such as number of shares, fill-price, total dr/cr, & timestamp of when it occurred.
* has_one `user` through `acc_id, source: user_id`
