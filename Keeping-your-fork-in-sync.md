How to keep your fork's branches in sync
======================================================================================================

Because a fork is created as a snapshot of another repository, the branches in the fork **don't** auto-update with the original repository. The syncing of branches between repositories must be done manually through the use of your local clone.

# Updating online
Open **your fork** of the repository. Click on Compare:

<p align="center">
<img src="https://i.imgur.com/qIvL9mk.png"/>
</p>

This will open a page titled Comparing Changes and if you look carefully you'll have jumped to the upstream version of the repository. If you were to do a regular pull request then this makes sense as you'd be bringing your changes into the upstream version. But in this case we want to flip the direction and pull changes from the original version to our fork.
You will get the notification "There isn't anything to compare. The original repository is up to date with all commits from your fork. Try switching the base for your comparison." Click on switching the base on this page:

<p align="center">
<img src="https://i.imgur.com/dF0elod.png"/>
</p>

Click on compare across forks to get back your base fork option. Change the head fork to the upstream original repository.
Then you get to see all the commits made to original repository after the day you forked it. Click on "Click to create a pull request":

<p align="center">
<img src="https://i.imgur.com/JyEr3ew.png"/>
</p>

Note that this pull request is to you! So you can confirm that it's ok and merge it when necessary. And if there are any merge conflicts then it's up to you to figure out what's gone wrong and sort them out. Give the pull request a title and maybe a description and click send pull request. On the next page, scroll to the bottom of the page and click merge pull request and confirm merge. Your fork will be updated!
# A more automatic way

There are two parts to this. The first part only has to be done once per local repository.

## One time setup:
1. Clone your fork (follow [this](https://github.com/RBCanelas/MOHID-Lagrangian/wiki/Setup-and-workflow-with-the-repository) `git clone git@github.com:username/fork.git`
1. Add a "remote" which points to the MOHID-Lagrangian repository: `git remote add MOHID-Lagrangian git@github.com:MOHID-Lagrangian.git`
1. Create a local branch to house the history of master: `git checkout --no-track -b master MOHID-Lagrangian/master` (Might be done multiple times if you delete your local copy of master).

## Every time you want to update:
1. Make sure you're on your local master branch: `git checkout master`
1. Fetch "MOHID-Lagrangian" history: `git fetch MOHID-Lagrangian`
1. Merge MOHID-Lagrangian version of master into your local version of master: `git merge MOHID-Lagrangian/master`
1. "Push" your local version of master onto your fork: `git push origin master`

The above example uses `master` as the branch to sync. Replacing `master` with any branch name syncs that  branch instead.

