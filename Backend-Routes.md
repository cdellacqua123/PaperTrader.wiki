# Backend Routes

## `session`
* `POST /api/session` - create new session (login)
* `DELETE /api/session` - end current session (logout)

## `users`
* `POST /api/users` - create new user (signup)
* `GET /api/users/:id` - returns user details (i.e. account(s) the user has)

## `accounts`
* `POST /api/accounts` - create new account
* `GET /api/accounts/:id` - returns current details of account
* `PATCH /api/accounts/:id` - edit current account
* `DELETE /api/accounts/:id` - delete account

## `trades`
* `POST /api/trades` - create new trade
* `GET /api/trades` - returns trading history of account