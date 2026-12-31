# glowing-enigma

The original `iwantcheckmate-assistant.user.js` is a browser userscript for
Chess.com analysis and post-game review.

## Roblox Luau chess engine

`ChessEngine.luau` is a standalone Roblox ModuleScript for a game. It provides:

- FEN parsing and serialization
- Legal move generation, including castling and en passant
- UCI move parsing and application
- Check, checkmate, and stalemate detection
- A bounded minimax search with alpha-beta pruning

Copy `ChessEngine.luau` into `ReplicatedStorage` and require it from a server
Script. The file is a single standalone Luau module.

```luau
local ChessEngine = require(ReplicatedStorage.ChessEngine)

local position = ChessEngine.positionFromFen(
	"rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"
)
local result = ChessEngine.findBestMove(position, 3)

if result then
	print(result.uci, result.score)
end
```

The search is intentionally capped at depth 4 to keep Roblox server execution
bounded. It is a lightweight game engine, not a replacement for Stockfish or
the browser userscript's Stockfish/Maia/Sparrow workers.
