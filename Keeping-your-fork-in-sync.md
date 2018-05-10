How to keep your fork's branches in sync with https://github.com/RBCanelas/MOHID-Lagrangian.
======================================================================================================

Because a fork is created as a snapshot of another repository, the branches in the fork **don't** auto-update with the original repository. The syncing of branches between repositories must be done manually through the use of your local clone.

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