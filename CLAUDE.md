# Fap Fap

Cameroonian trick card game, single file (`index.html`), no build step. First version 2026-12-26
(against 1 to 3 computer players); online play with friends 2026-12-28.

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

## Online with friends (2026-12-28)

The two-people button in the header opens Create / Join (name, 4-digit code, invite link `?room=1234`,
2 to 4 players, the creator starts the game). Same Firebase project as Draughts and Ludo, anonymous
sign-in; the Firebase scripts are loaded only when the player opens that screen.

- Room: `rooms/ff-<code>` with `host`, `status` (waiting | playing | abandoned), `seats/<uid>`,
  `game` (id, seed, players), `acts/g<id>/<n>` (one action per number), `presence/<uid>`, `left/<uid>`.
- Nothing but the seed and the actions is stored. Every device runs the same engine: it deals from
  the seed (`rnd`, a seeded generator online; never use `Math.random` for anything that changes the
  game) and applies the actions in order (`perform`). `me` is this device's index in `players`
  (0 in a local game); never assume the person is player 0.
- An action is written with a transaction on its number, so two devices can never both write
  action n. `netPump` applies the next action when the engine is waiting (`ready`).
- Reload or rejoin: the room code is kept in `localStorage` `fapfap-room`; `netStart` replays the
  whole log with no movement (`instant`), then goes on live.
- A player who left, or has been offline 15 seconds, is played by the host's device with the computer
  player (`netSub`). The host leaving closes the room for everyone. Rematch: the host starts the next
  game with whoever has not left.
- No Firebase rules change was needed: rooms not starting with `ludo-` are open to any signed-in
  player (as for Draughts). The hands can be worked out from the seed by someone who reads the
  database: fine between friends, not for strangers. Tightening this means new rules in
  `Ludo/database.rules.json`, published with Robert's yes.
- Counters: the host counts `start_online` and `end_online`.
- Tested 2026-12-28 with three headless browsers against the real database (create, join by link,
  reload and rejoin, a player leaving, a player offline, rematch, host closing). Not yet played by
  people on phones. No chat.
- Online nobody presses Next round: every device moves on by itself 4.6 seconds after a round ends.
- The computer player's own randomness must stay `Math.random` (`shuffle(x, Math.random)` in
  `dealUnseen`), so it never disturbs the seeded deal.

## Next

- Sound was offered and not yet asked for.

## Turn order (2026-12-29)

Robert: "we need to know somehow who plays after who. there needs to be some sort of visual to show that."
Play goes clockwise on screen (you, left, top, right). `drawOrder(order,cur,next)`, called at the end of the render
function, draws thin arrows in `#order` (an SVG under the seats) from each player to the one who plays after; the arrow
leaving the current player is lit and moving, the next player carries a "Next" tag (`.nxt`), and `#meTag` at the
bottom of the table stands for you ("You are next" when it is). Nothing is drawn with two players.
`next` is -1 on the last card of a hand: the winner leads the next one, so nobody is next yet.
