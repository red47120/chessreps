CHESSLAB v0.2 — REPERTOIRE TREE BUILD

Included:
- Folder-based repertoire organisation (White, Black vs 1.e4, Black vs 1.d4, etc.)
- Interactive legal-move board; enter moves by clicking pieces and destinations
- True branching tree: different moves from the same position become sibling branches
- Click a move in the tree to jump to that position
- Notes attached to any position
- Undo to parent position, board flip, return to start
- Lichess Masters Opening Explorer: popular moves and master-game counts for current FEN
- PGN main-line import into selected repertoire folder
- Full JSON backup/restore preserving all branches
- Basic move-reveal practice on saved leaf variations
- PWA manifest and service worker

Known limitations / next steps:
- Cloud sync is not implemented; use JSON backup to move between devices.
- PGN import currently imports the main line, not nested PGN variations.
- PGN export per selected branch is next.
- Stockfish browser engine is not yet bundled. It will be added as a separately loadable lightweight single-threaded WASM engine, with depth/time controls and evaluation display. This avoids downloading a large engine unless requested.
- Lichess Masters Explorer is the first opening database. It is free and keyless; Lichess own-game database integration may need authentication and will be assessed separately.
- The app uses chess.js and the Lichess Explorer API over the internet on first load/use.

Run:
- For quick local preview while online, open index.html.
- PWA service worker and installation need HTTPS or localhost.
- GitHub Pages: create a public repo, upload all files in this folder to repo root, enable Settings > Pages > Deploy from a branch > main > /(root). Open the Pages URL in Safari, Share > Add to Home Screen.

Important: Data is stored locally per browser/device. Export/import the JSON backup between devices until cloud sync is implemented.
