# API Endpoints
v1

## players
- `POST /api/players` - sign up a new user, returns current user information (the new user).

## games
- `GET /api/games/:id` - returns the information for a game: 1. game state, 2, current player, 3. winner, 4. board/tiles, 5. player 1 & 2 and their colors.
- `POST /api/games` - creates a new game (new board, state change to "started", and assigned players data), and return the new game.
- `PATCH /api/games/:id` - update a game, and return new current player, new state/winner, updated board/tiles.

Note: update game route will accept a pos (x, y) representing player's move and a the player id.
Note: update game only happens when current game state !== "end"
