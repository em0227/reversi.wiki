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
- v2 when there is login form, will add password_digest and session_token columns

## games
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `player1_id`       | UUID      | not null          |
| `player1_color`       | string      | not null          |
| `player2_id`       | UUID      | not null          |
| `player2_color`       | string      | not null          |
| `current_player`       | UUID      |    not null      |
| `board_id`       | UUID      |    not null      |
| `state`       | string      |    not null      |
| `winner`       | UUID      |         |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |                  |

- index on `id`, UUID
- `player1_id` & `player2_id` references players, and there should only be 2 players for 1 game
- state could be: "pending player", "started", "on-going", "end"

## board (is board needed?)
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `game_id`       | UUID      | not null          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |      

- boards are dependent on a game
- board will be something like a 2d array with tiles, ex: `[[tile, tile],[tile, tile]]`

## tile
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | UUID   | not null, primary key          |
| `board_id`       | UUID      | not null          |
| `row_index`       | number     |  not null          |
| `column_index`       | number     |  not null          |
| `color`       | string     |          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  |                        |

- tiles are dependent on a board
- a tile may not have been assigned to a color, so color could be null
