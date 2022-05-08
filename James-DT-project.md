# The Brief
## context
Kekule Games has asked me to make a renderer for their game platform. This platform allows python programmers to compete against each other in a chess like game.
### about the game. from their website
The Kekule Game of Life
Imagine a board game. It is played on a board of 100 x 100 squares. There are two players, red and blue. Each starts with a token, of their colour, in some random square on the board. Each token has a certain strength. The initial tokens are given a strength of 1.0. In each turn of the game, both play-ers get to decide what to do with each of their tokens. They can:
Hold the token where it is. This increases its strength by 0.1.
Move the token to an adjacent square. The token’s strength remains unchanged.
Split the token into two smaller tokens. The original token remains on its square with its strength di-vided by 2. The new token, with the other half of the strength, splits off into an adjacent square.
If two tokens of the same colour move into a square, their strengths are added into a single token of that colour. After each round, the board is assessed. If tokens of different colours occupy the same square, the one with the greatest strength prevails and the other is removed. The game continues until there is only one player left, i.e., the losing player has no more tokens on the board.
And now for the fun bit: the number of tokens grows rapidly with time. After a few hundred moves you may have several thousand tokens, each with a different strength, and you need to decide what to do with each one. Oh, and by the way, you get at most 7 seconds to decide what to do with all of your tokens. Impossible? Not so.
And now for the important bit: Players of the Kekule Game of Life never play the game; rather, they write software that plays their game for them on a virtual board. They each write a piece of computer code, written in the language python, that, given the state of the board by the controller program, decides what to do with each of their ‘tokens’. Players on the Kekule Game platform up-load their code where it plays matches against other player’s code, day and night. Winning or losing matches moves players up or down leaderboards withing leagues.
