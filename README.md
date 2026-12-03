# Tic Tac Toe

Two-player tic-tac-toe in HTML, CSS and JavaScript. X and O take turns clicking cells, the status line shows whose turn it is, and the game announces a winner or a draw. The restart button clears the board.

Play it here: https://sahziko.github.io/tic-tac-toe/

## How it works

The board is a 9-item array. After each move, `script.js` checks the eight winning lines (three rows, three columns, two diagonals). If none is complete and the board has no empty cells left, the game ends in a draw.

To run it locally, open `index.html` in a browser.
