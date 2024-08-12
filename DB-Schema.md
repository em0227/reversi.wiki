# Postgres Database Schema
## players

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| `id`              | string   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `id`, UUID
- index on `email`, `unique: true`
- index on `name`
- index on `session_token`, `unique: true`

## games
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `player1_id`       | string      | not null          |
| `player2_id`       | string      | not null          |
| `board`       | bytea      | not null          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `player1_id` & `player2_id` references players
- still checking what data type should the board be
