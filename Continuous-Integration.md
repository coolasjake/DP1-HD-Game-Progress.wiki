Continuous Integration is a practice within the software development industry, with the fundamental concept being keeping updates and new features up to date on the working repository - so that developers are always building off each others up to date code. Continuous Integration ties closely to Test Driven Development as in an ideal scenario iterations/iterations are checked with unit testing before being allowed to merge with the main repository. 

Our team implemented Continuous Integration heavily throughout this project primarily by using GitHub version control, which allowed team members to work on the project with their local repositories simultaneously before merging with others work frequently. Team members made sure to notify the team of their pushes using our team messaging Discord server - to ensure we were all aware of and working on the latest version of the project files. 

## Tools Used ##

**Github**
git clone - Clones the GitHub repository of choice
git pull - Pulls from the GitHub repository of choice
git push - Pushes added changes from the local repository to the repository of choice
git stash - Stashes current changes in case of merge conflict, allows user to work on and view latest version without losing their changes
git pop - Removes changes from stash and moves to current working repository
git apply - keeps changes in the stash but also adds them to the current working repository

**Discord**
Discord Pin - allows moderators to pin important messages
Discord Ping - allows members to tag a specific member to see a message

**GitLabs**

## Unit Testing ##
Whilst unit testing ideally is a key aspect of Continuous Integration unfortunately in Unity it is not a very realistic expectation. Due to the nature of 3D games relying on constant physics updates and input from playing hundreds of times per second it is not easy to write unit tests to see how a unit will perform as you would need to give it arbitrary parameters which would not be useful in a real player testing environment. 

To combat this members of the group were careful with what they pushed to the repository and rigorously play tested their changes before pushing. Another useful tool team members used in place of unit testing was Debug.Log("") which allows for the printing of a message to the console upon the calling of a method. This was useful as it gave static feedback to a constantly changing environment, allowing us to print things like "player is grounded" when a ground check was performed on the player. 

Additional information on how CI was setup for future integration can be found [here](https://drive.google.com/file/d/1UJ1-H1F96jqpNU3CTodcfOokDhqHZHGZ/view?usp=sharing)
