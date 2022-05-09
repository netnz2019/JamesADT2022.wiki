# The Brief
## context
Kekule Games has asked me to make a renderer for their game platform. This platform allows python programmers to compete against each other in a board game, however this board game is unlike any other as a human **never** plays the game instead they write a python program to play their strategy for them. 

The games are played as a tournament with prizes for the top players within a leaderboard and league system. these tournaments are called matches in which 2 players play 11 rounds against each other . A round is played in turns. A turn is defined as the process of receiving the board, making decisions about each of a players tokens, and returning those decisions to the controller program. A round finishes when 1 of 3 things happen:
1. A player wins by being the only colour left on the board.
2. 2000 turns have occured in this case which ever player has the most accumulative strength wins.
3. The round has been running for 1 hour.

##Where I come in
These Match's output a huge amount of data in the following data structure.

`match-xxx
--game_id.log
--player1_username.log
--player2_username.log
--game_id.gamelog`

the last log file in this list (game_id.gamelog) contains an output of the board at each turn in a python list format.
this might be the first turns output in the file `[(46, 98, 1.1, 'R', 0), (98, 88, 1.1, 'B', 1)]` this is a list of tuples with each tuple being a "token" following is the format of these tuples `(x coord, y coord, strength, player colour, block id)`
these lists get **a lot** more complex as the round goes on below is an example list after approx 20 turns
`[(45, 98, 0.8, 'R', 5), (46, 97, 0.8, 'R', 2), (46, 98, 0.8, 'R', 0), (46, 99, 0.8, 'R', 8), (47, 96, 0.8, 'R', 9), (47, 97, 0.8, 'R', 11), (47, 98, 1.6, 'R', 12), (97, 87, 2.0, 'B', 13), (98, 88, 1.0, 'B', 1), (99, 87, 1.0, 'B', 7)]`

this output file is for all 11 rounds so in order to separate out games a separating line has been added in the format of `game = round number` see below
`
game = 0
[(46, 98, 1.1, 'R', 0), (98, 88, 1.1, 'B', 1)]
[(46, 98, 1.2, 'R', 0), (98, 88, 1.2, 'B', 1)]
[(46, 98, 1.3, 'R', 0), (98, 88, 1.3, 'B', 1)]
[(46, 98, 1.4, 'R', 0), (98, 88, 1.4, 'B', 1)]
[(46, 98, 1.5, 'R', 0), (98, 88, 1.5, 'B', 1)]
[(46, 97, 0.8, 'R', 2), (46, 98, 0.8, 'R', 0), (98, 88, 1.6, 'B', 1)]
...
game = 1
[(87, 26, 1.1, 'B', 1), (88, 51, 1.1, 'R', 0)]
[(87, 26, 1.2, 'B', 1), (88, 51, 1.2, 'R', 0)]
[(87, 26, 1.3, 'B', 1), (88, 51, 1.3, 'R', 0)]
[(87, 26, 1.4, 'B', 1), (88, 51, 1.4, 'R', 0)]
...
`

## the programs purpose
The program needs to get these log files from an S3 bucket on AWS (Amazon Web Services) and then turn them into a visual representation of the board at each turn.

I have been provided with some examples of their old scripts output. see below
//TODO add example board picture
they want me to make this in an oblique view. see below
//TODO add oblique view

## nitty gritty
They have provided me with a list of inputs and desired outputs, listed below
### Inputs
* Game ID as a cmd line arg
* Round ID as a cmd line arg
* AWS credentials as a env var
* Kekule Games API credentials as env var
### Outputs
* update the matchs status in their DB (Via a provided API)
* an MP4 file of the specified round. saved locally
* above MP4 file uploaded to S3



## MVP (Minimum Viable Product) requirements
* Pull logs from S3
* 



