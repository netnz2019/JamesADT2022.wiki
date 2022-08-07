# Project log

9/05/22 Writing Brief
> I wrote up the brief see the wiki page

9/05/22 Meeting with Stakeholder
> Discussed project requirements including MVP (Minimum Viable Product) and nice to haves as well as mathematical algorithms to rotate the "board" by 30 degrees to make it oblique.  
> The Brief already has these things added to it

16/05/22 Created flowchart of program processes
>![Flowchart](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/renderer%20flow%20chart.jpg)

Date 16 - 22 May
***
## What I did (programming)
In this sprint I set up the initial data loading and checking systems within the code I also partly added the code needed to manage the secrets and env vars that the program works with as well as this I added error checking and handling as I went along. I began to program the code that actually turns the inputted data file into an image.

![test.png](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/test1.png)
example image from drawing code so far.

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj1.png)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm1.png)
Commits

## Testing
I tested the following
* Command line input constraints & Game ID validation.  this consists of 2 arguments: the Game ID (GID), and the Round ID (RID). I checked the first by inputting the following GID's -1, 0, 50, 5000. The results of these tests were the following: -1 failed returning "-1 is an invalid Game ID", 0 succeeded, 50 succeeded, 5000 failed with "5000 Does not exist on the system" since there is no game with ID 5000.  for the Round ID I tested with the following: 0, 1, 6, 11, 12. 0 and 12 failed as they should have. 1, 6, 11 succeeded.
* Pulling logs from S3. This is a it works or it doesn't situation as such it was pretty easy to test. I tested it by running the program to the point where it downloads logs from S3 and then checked if the file was downloaded which it was
* x, y coords checking. x, y coordinates should always be between 0 and 100 (exclusive). In order to test this I ran some boundary tests of the numbers -1, 0, 1 and 98, 99, 100 as well as a few randomly chosen ones throughout.  -1 and 100 failed as they are outside the board. The rest of the test numbers passed.

## Bug Fixes
* Warnings.warn throwing error
> I solved this by removing the raise in front of warning.warn. I had written the line like this `raise warnings.warn(...` all i had to do to fix this bug was remove raise so the line looks like this `warnings.warn(...` 
* Turn class was not updating turn number automatically
> I solved this by adding () after where I was initializing the Turn class as before I only had `a = Turn` it should have been `a = Turn()`

Date 23 - 29 May
***
## What I did (programming)
In this sprint I added most of the code to generate the images and then convert them to a video

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj2.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm2.PNG)
Commits

## Testing
I tested the following
* Command line args - are being received and checked correctly.  Checked by pausing the scripts execution and checking the argument variables were correct
* image generating - the images are being made and saved successfully  Checked by opening the file path where images are supposed to be saved and confirming the images were there
* Pushing Videos to S3  - the video is being pushed to the right s3 bucket correctly.   Checked by opening the S3 bucket and validating that the file exists
* video composing -  I was using the wrong codec so the customer was not able to use it. this was an easy fix after figuring out what codec needed to be used.

## Stakeholder meeting
We discussed how the project was going and operating, the stakeholder was happy with my progress so far.  
We also discussed adding some extra features. here are my notes on where the extra features should go and what they do
![notes](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/p2.jpg)


Date 30 May - 12 June
***
## What I did
Not a lot of progress was made in this timeframe due to other external factors however I did have a stakeholder meeting in which we discussed the video output in more depth.


## Stakeholder meeting
see last week's notes for photo of the render. I had provided the stakeholder an initial output and he had asked me to add a few graphs being a total strength graph, "kill" counter, histogram of token strength, and a token counter.  
The total strength graph should show the cumulative strength of a players tokens on the board. This graph should crupple into itself as more data is given.  
The kill counter should show the total amount of tokens "crushed" by each player's tokens.  
The histogram should be a bar graph that shows a count of the amount of tokens with x strength on each turn.  
The token counter should simply show how many tokens are on the board.

Date 13 June - 19 June
***
## What I did
Once again not a lot of progress was made however I did add a base to the board which I am going to show to my stakeholder to see if he wants it adjusted

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj3.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm3.PNG)
Commits

Date 20 - 26 June
***
## What I did (programming)
# Stakeholder improvement below!  
This week I added all of the extra data graphs and keys around the board. I also changed the token representation to be 3d **which is a stakeholder requested improvement** from the original flat design. I am going to show the current board output to the stakeholder to see if they want anything adjusted. I also need to discuss with them about the player colours in the top right hand corner instead of a "kill counter" since I decided not to put the counter in there as It has no relevance to the game and otherwise you can't tell which colour each player is. See below for an example board

![board](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/355.png)
Example Board

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj4.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm4.PNG)
Commits

## Testing
I tested the following
* Total strength graph - tested with different match's and with the maximum amount of data it will receive to make sure it will automatically scale as turns are added  
* token strength histogram - tested with different match's to ensure it can handle several different token strengths. I did have an issue where eg. there are 1000 tokens at strength 1.5 and 2 are at 5 where you cannot tell how many tokens with strength 5 are there because the scale becomes too big. to fix this I changed the y axis to a logarithmic scale.  
* token counter  - checked that the number displayed is correct by pausing the execution of the script and checking the length of the token list. it was accurate.  
* player identifier - checked using the Kekule Games API that the players were being correctly coloured as they would have been when the game server was running. it was correct.  


Date 27 June - 4 July
***
## What I did (programming)
# Stakeholder improvement below!  
This week I added the option to render the board in a "dark mode". I also showed my stakeholder the board and **he suggested that I remove the border from the plots around the board in order to make them larger.** I have yet to implement that but will be investigating and implementing in my next commit.

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj5.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm5.PNG)
Commits

## Testing
I tested the following
* Dark mode rendering - tested by enabling and disabling dark mode using the --dark command line flag. I did this to make sure that the colours all changed into and out of dark mode correctly which they did.
* Speed changes - tested by using the command line flag --speed x with x being the speed in %. I tested it with several different speeds to ensure it would be sped up and slowed down correctly.  
 
Date 4 July - 10 July
***
## What I did (programming)
# Stakeholder improvement implemented
This week A LOT of progress was made. On the renderer I implemented the stakeholders feedback by removing the borders around the plots. I also added comments to the script as well as an offline command argument so that the renderer can be run without using S3 or notifying the Kekule Games API. I also added unit testing for the renderer. Since I do not want to have to manually run the unittest everytime I change the script I have set up Github Actions to run the unit tests every time I push to the master branch this saves a lot of time and reduces the chances an error will get to the final product.

![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj6.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm6.PNG)
Commits

## Testing
I tested the following
* Removal of borders. I checked this had happened by looking at the output image. The border had been removed and it made a small difference
* Automatic unittesting. I tested this by pushing code to Github that should fail and it did fail as you can see in the commit log screen. I then pushed code that should succeed in order to verify that it worked when everything was correct

Date 11 July - 24 July
***
School holidays no progress made

Date 25 July - 7 Aug
***
I am collating 2 weeks into one as not much programming progress has been made.  
In the past 2 weeks I fixed one cosmetic error that my **Stakeholder** pointed out to me which was that there seemed to be 101 squares instead of 100. I have now fixed this issue simply by reducing the number of lines made at the start of the program. All the other progress was on relevant implications and tidying of the log.

Nothing has changed on my project board in the last 2 weeks
![project](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/proj6.PNG)
Project screen

![commits](https://github.com/netnz2019/JamesADT2022/blob/main/wiki%20files/comm7.PNG)
Commits

