# wallgo

Cordon: three games for phones in one HTML page. A wall-building board game and two solo puzzles.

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

Everything lives in `index.html`. There is no build step and nothing to install. To update the games, replace `index.html`.
