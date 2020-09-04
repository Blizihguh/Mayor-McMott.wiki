Tic-Tac-Toe is a very basic children's game for two players. But then, you knew that already.

For a complete listing of the rules of Tic-Tac-Toe, see [the Wikipedia article on it](https://en.wikipedia.org/wiki/Tic-tac-toe).

# Tic-Tac-Toe Commands

## !start/!vc
Syntax: !start tictactoe <@player_X> <@player_O>
* The first mentioned player will play X, the second will play O.

## !move
Syntax: !move <x_coordinate> <y_coordinate>
* <x_coordinate> and <y_coordinate> can correspond to any open tile from 1 to 3.
* If it is the turn of the player who sent the message, and their chosen tile is open, they will make their move in that tile. (1,1) is the upper-left square; (3,3) is the lower-right.

## !end
Syntax: !end
* Exits the game.