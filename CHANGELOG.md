# Changelog

## 9.5

- Added PGN copy and download controls to post-game review.
- Added a current-position FEN copy control.
- Added arrow-key, Home, and End navigation for the review board.

## 9.4

- Added local Stockfish model choices from 15.0 through 19.0.1, with the appropriate engine assets and per-model settings.
- Preserved the selected local engine between sessions. Stockfish 15 reports when the page lacks the cross-origin isolation it requires.
- Added a searchable opening explorer for White, Black, or your side, with progressive loading and tracking of the current game's opening line.
- Added troll move suggestions: queen sacrifice, odd move, quiet move, underpromotion, king move, pawn push, castle/flank setup, and selectable alternatives.
- Added a configurable evaluation floor down to -5 pawns, with qualifying alternative suggestions when a selected style is unavailable.
- Added hanging-piece bait, stalemate trap, perpetual-check hunt, and minor-piece sacrifice suggestions.
- Added descriptions for each troll style and a warning that multi-line analysis can be much slower.
- Made troll searches faster by reducing candidate lines to four and searching at about 70% of the selected depth.
- Set the userscript version to 9.4.
