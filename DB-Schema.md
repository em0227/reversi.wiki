# Postgres Database Schema
## players

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| `id`              | UUID   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  |               |

- index on `id`, UUID
- index on `email`, `unique: true`
- index on `name`
- index on `session_token`, `unique: true`

## games
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `player1_id`       | UUID      | not null          |
| `player1_color`       | string      | not null          |
| `player2_id`       | UUID      | not null          |
| `player2_color`       | string      | not null          |
| `current_player`       | UUID      |    not null      |
| `state`       | string      |    not null      |
| `winner`       | UUID      |         |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |                  |

- index on `id`, UUID
- `player1_id` & `player2_id` references players, and there should only be 2 players for 1 game
- state could be: "pending player", "started", "on-going", "end"

## tile
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `game_id`       | UUID      | not null          |
| `player_id`       | UUID     |          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |                        |

- tiles are dependent on a game
- a tile may not have been assigned to a player, so player_id could be null
- still thinking should I put player_id or the color as the column
