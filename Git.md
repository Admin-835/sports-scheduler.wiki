# Git Version Control
Git is a version control system used to organize code written by multiple programmers at the same time. This guide will contain the main functions necessary for contributing to the project. In order to use git, you must [download](https://git-scm.com/downloads) and install it.

## Cloning
In order to copy the code onto your local machine and have it viewable in your instance of Visual Studio, run the following command in your terminal:
  
`git clone [github link]`

If you would like to clone the repo directly in Visual Studio, you can go to the top toolbar and select Git > Clone Respository and paste the link from there.

You can find this link in the Code page on Github:  

![image](https://user-images.githubusercontent.com/105574199/168488241-51930221-3f52-43fc-bbec-aceddc05ea43.png)

## Making Changes
In order to make changes to the code, the following steps must be followed carefully especially if you have little to no git experience.

First, you must create a new branch off of main. Doing this creates a copy of the most up to date version of the project to allow you to make your own changes independent of other programmers.

`git branch [branch name]`

The name of the branch should relate to the specific task you are working on. Run the following command to the checkout your newly created branch:

`git checkout [branch name]`

You can verify you are on the correct branch by using this command (it should be highlighted green):

`git branch -a`

At this point, you are free to make your changes and implement the task you have been assigned. Once you are done and ready to submit your code for review, use the following command:

`git add .` -or- `git add [filename]`

Using the first command will stage all of your changes while the second will only stage files that you specify. In order to commit your changes to your local machine:

`git commit -m "[commit message]"`

The commit message is just a small piece of text explaining what was completed with your changes. In order to push your commit to the remote repository:

`git push origin [branch name]`

At this point, go to github and open up a pull request for the branch you just pushed. Comments will be added by the reviewers and those changes must be resolved before the PR can be completed. Making more changes requires you to repeat the three commands directly above this paragraph each time you want to resubmit. Once all of the changes are complete, merge conflicts must be addressed. Merge conflicts occur when other programmers complete PRs while you are still working on an older branch. If the PR says there are merge conflicts, you must complete the following steps:

`git checkout main`

`git pull`

These two commands are used to switch into the main branch and pull all of the changes that other programmers have made onto your local device. Next, check out the branch your changes are in:

`git checkout [branch name]`

Use the following command to merge main into your branch:

`git merge main`

This is where you will need to address merge conflicts either in the terminal or in visual studio if you use their built in git functions.

Once the conflicts are resolved, use the add, commit, and push commands one last time and a project administrator will approve your PR.

