# Summary
This assignment involves setting up git and a linux SSH script
# Commands
* `git clone GITHUBURL`: clones a GitHub repository using CLI
* `git add .`: files can be specified or a period can be used for current directory
* `git status`: check whether you are up to date with the master branch
* `git commit -m "MESSAGE"`: commit to your master branch with a message, otherwise a fie will be opened you can enter a message in
* `git push`: pushes your commit to the master branch.
* `git pull`: pulls the repository to update your repository with the master branch.
* `git config user.email/name USER/EMAIL`: config your github login
* `mkdir -p DIRECTORY/{DIRECTORY2,DIRECTORY3}`: a version of mkdir that allows you to create a directory and multiple directories within that directory.
# Notes
* We begin this assignment by installing git on our docker01. By pulling it down using `git clone` we can access our git files and upload our own files. IMPORTANT GitHub has changed its authentication method and now requires a randomly generated string to be entered. You have yours somewhere. Since we are cloning a technically empty repository we need to use `mkdir` to make our directories within the GitHub Repository. Within a directory we then make a test file where we `echo` our text into a README file.
* We then clone our repository onto mgmt01. We then add a new directory for mgmt01. Into a readme file we `echo >> $HOSTNAME` to send our computer's hostname to a readme file.
* Back on docker01 we can pull the new changes to update our computer with the master branch.
* We then need to install git and clone our repository to web01. We make a new directory for linux and add the necessary code to enable ssh.
* We then create a new key on web01. By then copying it too our github repository we can push it and then pull it down on docker01. We then create a new user who will only be able to login via private key.