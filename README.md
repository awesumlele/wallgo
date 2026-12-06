# wallgo

Cordon: six games for phones and tablets in one HTML page. A wall-building board game, two solo puzzles, Flying Chess, Snakes and Ladders and Connect 4.

Play it: https://awesumlele.github.io/wallgo/

Pick the game at the top of the New game sheet.

## Walls

- Two rule sets: Classic, and Devil's Plan (square and round pieces, one wall break each).
- 2 to 4 players, any mix of humans (pass and play) and bots (easy, medium, hard).
- Boards of 7x7, 9x9 and 11x11.

## Knight's Tour

- Land a knight on every square of the board, once each.
- Trial: 6x6, 7x7 and 8x8 in a row inside 60 minutes. A dead end wipes the board.
- Practice: one board, no clock, undo as often as you like.
- Watch: the page draws a full tour.

## Magic Square

- Fill a 7x7 grid with 1 to 49 so that every row, every column and both long diagonals add up to 175. The 1 is fixed in the middle of the top row.
- Trial: 60 minutes and no running totals. Check the grid when it is full.
- Practice: no clock, and every line shows its total at the edge.
- Watch: the page fills the grid by the up-and-right method.

## Flying Chess

- Aeroplane chess (飞行棋) for 2 to 4 players, any mix of humans (pass and play) and bots (easy, medium, hard).
- 2 or 4 planes each. Take off on a 6, or on a 5 or 6.
- Own-colour squares jump 4 on, the dashed shortcut flies 12 on, landing on rivals sends them home, and the centre needs an exact roll.

## Snakes and Ladders

- The classic 10x10 board, 2 to 4 pawns, each moved by a human or a bot.
- Tap the board or Roll. Ladders climb, snakes slide you down.
- Finish on an exact roll to 100 (extra steps bounce back), or with any roll that reaches it.

## Connect 4

- The classic 7x6 frame, red against yellow. Each side is a human or a bot (easy, medium, hard).
- Tap a column to drop a disc. Undo takes back your disc and the bot's reply.
- The badges keep the score across games, and Play again lets the other player start.

Everything lives in `index.html`. There is no build step and nothing to install. To update the games, replace `index.html`.
