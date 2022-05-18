# The Brief
## context
Kekule Games has asked me to make a renderer for their game platform. This platform allows python programmers to compete against each other in a board game, however this board game is unlike any other as a human **never** plays the game instead they write a python program to play their strategy for them. 

## About the Game
The kekule Games Game of life is played on a board consisting of 100 by 100 squares. At the beginning of the Match players are given a "Token" with a strength of 1.0. On a players turn they are able to choose what they want to do with this Token either moving it, splitting or staying where they are. The aim of the game is to crush your player into oblivion by jumping into the same square as your opponents token with a higher strength then they have

The Kekule Games platform operates as a ongoing tournament beginning at the start of a month and ending at the end of the month. during the month players will play at least 2 Matches every 24 hours with a match taking a max of 11 hours. these matches are then ranked and the players placed on a leaderboard with prizes being paid at the end of the month to the top players.

# Namiculture
Match = 11 rounds

Rounds are conditional they are made up of Turns the amount of turns is dynamic however there can never be more than 2000 turns in a round. A round cannot run for more than 1 hour. A round will also finish if a player wins.

Turn = The process of receiving the board, making decisions about each token, and returning those decisions to the controller program

## Where I come in
These Match's output a huge amount of data in the following data structure.

> match-xxx  
> --game_id.log  
> --player1_username.log  
> --player2_username.log  
> --game_id.gamelog

the last log file in this list (game_id.gamelog) contains an output of the board at each turn in a python list format.
this might be the first turns line in the output file `[(46, 98, 1.1, 'R', 0), (98, 88, 1.1, 'B', 1)]` this is a list of tuples with each tuple being a "token" following is the format of these tuples `(x coord, y coord, strength, player colour, block id)` note that this program will not use the ID's
these lists get **a lot** more complex as the round goes on below is an example list after approx 20 turns
`[(45, 98, 0.8, 'R', 5), (46, 97, 0.8, 'R', 2), (46, 98, 0.8, 'R', 0), (46, 99, 0.8, 'R', 8), (47, 96, 0.8, 'R', 9), (47, 97, 0.8, 'R', 11), (47, 98, 1.6, 'R', 12), (97, 87, 2.0, 'B', 13), (98, 88, 1.0, 'B', 1), (99, 87, 1.0, 'B', 7)]` 
hence why a program is required to process this file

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
`
***
`
game = 1
[(87, 26, 1.1, 'B', 1), (88, 51, 1.1, 'R', 0)]
[(87, 26, 1.2, 'B', 1), (88, 51, 1.2, 'R', 0)]
[(87, 26, 1.3, 'B', 1), (88, 51, 1.3, 'R', 0)]
[(87, 26, 1.4, 'B', 1), (88, 51, 1.4, 'R', 0)]
...
`
The program will need to be able to handle this

## the programs purpose
The program needs to get these log files from an S3 bucket on AWS (Amazon Web Services) and then turn them into a visual representation of the board at each turn and then export to an MP4 file.

I have been provided with some examples of their old scripts output. see below
//TODO add example board picture
they want me to make this in an oblique view somewhat like below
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
* Written in Python 
* Pulls logs from S3
* render oblique board representation
* convert to MP4
* upload to S3
* update DB
* "be cool"

## Extra "nice to haves"
* tokens have a 3D aspect to them selfs. like below
* board has a granite looking base

## resources I have been provided
* I have been given some equations to translate a x, y coord to an oblique x, y coord. see below.
* I have also been given some designs I could use for the "nice to have" 3D aspects of the tokens

## Required checks
Since the data should always be correct these checks should not be needed but still need to be implemented just in case

* When receiving the game id check the ID is valid. This can be done using Kekule Games' API
* Check / Handle. file paths with in S3. this can be done with Pythons try except
* Check that x, y coords in the tuple list are between 0 and 100
* verify that S3 has uploaded the final file. this can be done via the AWS S3 API



