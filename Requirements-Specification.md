Welcome to the prog2006assignment1 wiki!

# Requirements Specification
This project is a module for visualising and analysing Go game problems.
This project will represents the game state and the stones on the board in a window with graphics.

## Game rules
The window shows
* the board
* the stones
* the bowls
* the scores

It follows the core go game logic like
* Allow/not allow legal/illegal moves
* Remove the stones when they are captured
* Count the scores
* Ko rule

## UI
Press `Q` or close the window to quit the game.
//
Using mouse, you can drug and drop a stone from the bowl to the board to play the game. 

## Loading SGF files
* Loading board state from SGF files.
* Updating the board state (game moves).
* Updating the board state via computer-generated moves, for example:
  * Find (a set) a single white move that eliminates the most black stones (exhaustive search)
  * Find (a set) a single white move that extends the degrees of freedom of a group

## Others
Program can answer simple game state questions like:
* How many white (black) groups are on the board?
* How many degrees of freedom a given group has?
