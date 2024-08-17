# Postgres Database Schema
## players

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| `id`              | UUID   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  |               |

- index on `id`, UUID
- index on `name`
- v2 when there is login form, will add email (check for uniqueness), password_digest and session_token columns

## games
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `black_player`       | Player      | not null          |
| `white_player`       | Player      | not null          |
| `current_player`       | Player      |    not null      |
| `state`       | string      |    not null      |
| `winner`       | Player      |         |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |                  |

- index on `id`, UUID
- `player1_id` & `player2_id` references players (many to many), and there should only be 2 players for 1 game
- state could be: "pending", "active", "new", "complete"

## board 
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `game_id`       | UUID      | not null          |
| `board`  | text[][]  | not null                       |

- boards are dependent on a game (one to one)
- board will be something like a 2d array with tiles, ex: `[['', 'black'],['white', '']]`