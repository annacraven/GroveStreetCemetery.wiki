* Set Up
  + `git clone <the url from the repo`>
  + go into the directory, and do `git remote add origin <the url from the repo>` *you can skip this step if you're not going to push until we're all in class together.*
  + On your computer, you should have a copy of the repo. You should have one branch, `master`, on which you do not make changes. This branch should always be the same as what is on the repo. If you want to make your local `master` the same as the remote `master`, run `git pull origin master` while you are on branch master.
  + Then, create a new branch for your changes. `git checkout -b <new branch name>`.
* Work
  + Make all your changes on this new branch. To check which branch you are on, run `git branch` or `git status`.
  + When you are finished making changes, run these commands:
```
git add .
git commit -m "commit message"
```
* If you have more than one commit, it's generally easier to squash them (make them all one commit) before rebasing. If you want to do that, I'll show you how.
* Pushing to GitHub
  + checkout to master -- `git checkout master`
  + make your master the same as the remote master -- `git pull origin master`
  + checkout to your branch
  + rebase your branch onto master -- `git rebase master`. What is this? If master has changed while you were making changes to your branch, you need to get those changes, then add your own changes on top of it. 
  + You may get some merge conflicts. Go to the file where it says there is a conflict, and resolve them. Then do
```
git add .
git rebase --continue
```
  + Now your changes have been added on top of whatever changes happened to master. Run `git log` to check that your changes are the most recent commits, and the rest of the commit history looks good.
  + `git push origin <your branch name>` **Don't push to master, never push to master.** 
  + Now your code will be on the github in a new branch, so we can all see it. When we're ready, we can merge it into master, and it will officially be part of the project.

* Terminology:
  + local refers to the copy of the project that is on your computer. remote refers to the copy that is on github. We'll also refer to it as origin.
  + you can have different versions of the project on different branches. 

* Helpful Commands
  + `git status` -- See what files have been changed
  + `git log` -- See the commit history
  + `git checkout <branch name>` -- Change to a different branch
  + `git branch` -- See what branches you have
  + `git checkout -b <new branch name>` -- Create a new branch and change to it
  

