The main tool I used while programming was Pycharm in this case the professional version. I absolutely love this tool, Pycharm is an IDE (Integrated Development Environment) that allowed me to do everything from Git push and pulls, Unit Testing to S3 browsing and debugging. Pycharm was instrumental in getting a good outcome because it allowed me to, for example, when I was having an issue with my variables pause the programs execution and check the variables it had. It also allowed me to insert the required environment variables for my program to be able to run as it won't run in just any terminal since it needs the environment variables. Pycharm also let me easily confirm that my program had uploaded to S3 amongst a plethora of other uses. Github was the second tool that was imperative to the development of this program, Github, while versioning my code through Git also contained my project log as well as my kanban board. Once again containing several very useful tools into one which helped to speed up my development flow and reduce clutter therefor improving the outcome. Github was also a sort of backup in case my computer happened to fail or I did something dumb with my code. I would have been able to rewind and recover the code I had pushed. These programs had lots of advantages however there were some disadvantages for example with Pycharm It sometimes makes things more complex than they need to be. For example if you want to give a program command line arguments you have to follow thorough 3 menus to change that rather than if you were using a console you would simply append them to the command. Github has very few disadvantages from my view however the major one is that it only backups code that has been "committed & pushed" so if you forget to push you don't have any backup of that code. The final program will run on an AWS server inside a Docker container so as I was developing I was pushing the code to AWS ECR (Elastic Container Repository) meaning that not only did I have Github for version control I also had a backup of the code in AWS. If I had needed to I would have been able to recover my code from the Docker container as well.


Privacy
Privacy is the idea that some information should be keep private and away from peering eyes.
This is important because information like
* Passwords
* Emails
* Usernames
* Names
* Code
* Logs
Should not be shared or accessible to more people than is absolutely necessary.

I addressed the privacy of my program by doing the following
* Using Environment Variables
* Using command line arguments
* Not hard coding passwords
* adding an offline mode in case info should not be uploaded
These things are very effective in keeping confidential information private. These methods stop info being hard coded and sitting there just waiting for someone to stumble on and abuse.

aesthetics
Aesthetics is all about looks and beauty. Since my program is all about taking a nasty, unattractive text file and turning it into a pleasing and appealing video it is imperative it looks good.

I made my program aesthetic by:
* using a red, blue black and white colour scheme
* giving the "board" grid a base to make it appear to have some thickness
* using the same colour for all my graph data
* attempting to fill empty space so the video looks exciting and busy
* having the strength of tokens change their colour

The above points appear to be quite effective in making the output aesthetically pleasing. I think the most consequential action in the above list is the base on the board. I feel it really helps to make everything in the video feel bold and strong. The base also helps to draw your eyes directly to the board.

sustainability and future proofing is the idea that something should last and work into the future as things change.

I made my program future proof by:
* Commenting my code
* Using well maintained libraries'
* Using library's instead of manual API calls
* Designing with a LTS version of Linux in mind for deployment

I think the above will be effective at making my code future proof and sustainable because code commenting will make it easy for someone else to understand and update in the future. Using library's means instead of needing to update every API call when a new version is released the library can just be updated.

functionality is the practicality and or the usefulness of a thing in this case a program. It is imperative the functionality of this program be practical and reliable especially since this program will run unsupervised on a remote machine most of the time.

I have made my program functional by:
* not over complicating input variables


## Final walkthrough
[click here](https://drive.google.com/file/d/1Zq5gKlTHRndYY3hUjtLDuMYOnr7Ou87V/view?usp=sharing)