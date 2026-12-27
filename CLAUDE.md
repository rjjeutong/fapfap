# Fap Fap

Cameroonian trick card game, single file (`index.html`), no build step. First version 2026-12-26:
one player against 1 to 3 computer players. No online play yet.

- Repo: https://github.com/rjjeutong/fapfap (branch `main`, GitHub Pages, must stay public)
- Live: https://pocketgamehouse.com/fapfap/ ; the home page tile is in the `rjjeutong.github.io` repo.

## Rules (confirmed by Robert, 2026-12-26)

- 32 cards, 3 to 10 in four suits; five each. Follow the suit led if you can; the highest card
  of the suit led takes the hand and leads the next.
- Five hands; whoever takes the last one wins the round (1 point). Last hand with a 3 = kora
  (2 points); last two hands with 3s by the same player = double kora (4 points).
- Dealt hands that win at once (1 point): five cards adding up to 21 or less, or three 7s.
- First to 5 points wins the match. The round winner leads the next round.

## Code notes

- Cards are never cleared during a round (Robert, 2026-12-26): each player's cards stack in
  front of them left to right (`hist`, `.stack`), the card that took each hand keeps a gold
  outline. A played card is seen travelling from its player (`flyFrom`, `srcSpot`).

- Text is in `STR` (English and French) and read through `L()`; every new player-facing string
  needs both. Language is `localStorage` `pgh-lang`, shared with the whole site.
- The computer (`aiPick`) does not see other hands: it deals the unseen cards at random many
  times, plays each deal out, and keeps the card that most often takes the last hand.
- `window.__fap` exposes state and `play` for tests. Do not name a top-level variable `top`,
  `name`, `status` or other `window` properties (a `top` clash broke Pick 2 once).
- Straight ASCII quotes only; accents in strings are written as `\u` escapes.

## Counts (2026-12-27)

`pghCount('fapfap', key)`: `start` (player's first card of a match), `round`, `match_win`, `match_loss`. See the Ludo repo's `database.rules.json` (`stats`) and pocketgamehouse.com/stats.html. Cloudflare Web Analytics line before `</body>`.

## Next (asked by Robert, 2026-12-27)

- Online play with friends, like Draughts and Ludo: room code, invite link, names, rejoin after a
  dropped connection, rematch. Reuse the shared Firebase project and the patterns in the Ludo repo
  (rooms, rules in `Ludo/database.rules.json`). Not started.
- Sound was offered and not yet asked for.
