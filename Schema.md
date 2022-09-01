# Postgres Database Schema
## `users`
**Column Name** |**Data Type**| **Details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | string    | not null
`updated_at`      | string    | not null

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `profiles`
**Column Name** |**Data Type**| **Details**
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, foreign key, indexed
| `weight`      | float     | not null              |
| `height`      | float     | not null

+ `user_id` references `users` 

## `sessions`
**Column Name** |**Data Type**| **Details**
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, foreign key, indexed
| `type`        | string    | not null, indexed     |
| `created_at`  | string    | not null
| `updated_at`  | string    | not null

+ `user_id` references `users`
+ index on `type`

## `exercises`
**Column Name** |**Data Type**| **Details**
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `created_at`  | string    | not null
| `updated_at`  | string    | not null

## `session_exercises`
**Column Name** |**Data Type**| **Details**
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `session_id`  | integer   | not null, foreign key, indexed
| `exercise_id` | integer   | not null, foreign key, indexed
| `created_at`  | string    | not null
| `updated_at`  | string    | not null

+ joins table
+ `session_id` references `sessions`
+ `exercise_id` references `exercises`

## `sets`
**Column Name** |**Data Type**| **Details**
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `exercise_id` | integer   | not null, foreign key, indexed
| `reps`        | integer   | not null
| `created_at`  | string    | not null
| `updated_at`  | string    | not null

+ `exercise_id` references `exercises`

