# Current Branching Guide

Staging Branch: 2.0.0
Release Branch: Master

## Starting Development 

Before we can start development, we need to refresh all branches from the latest GitHub repositories, especially for the `master` and `2.0.0` branches. Please go to your project, move to the master branch, and then delete the `2.0.0` branch if any. To do that please follow this instruction below:

```shell
cd \xampp\htdocs\[venndor]\finance
git checkout master
git branch -D 2.0.0
git fetch origin 2.0.0:2.0.0
git checkout 2.0.0
git branch -D master
git fetch origin master:master
```

## Creating Development Branch

After that, now we can create the development branch
```shell
git checkout 2.0.0
git checkout -b [new_branch_name]
```

## Commit Guide
After development was done, please add ONLY the file that has been changed.
Please check the changes, by executing `git status`.

```shell
On branch feat/modul_pusat
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   index.php

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	a.php
        media/upload/b.jpg

no changes added to commit (use "git add" and/or "git commit -a")
```

As we can see, there are three changes `index.php` and `a.php`. Now, we need to add three of files.
```shell
git add index.php
git add a.php
git add media/upload/b.jpg
```

after that you can go for commit message.

```
git commit -m "COMMIT_MESSAGE"
```

## Completed Development

After development was completed, before we push to Github we need to rebased it first.

```shell
git pull --rebase origin 2.0.0
```
Check if has a conflict, you need to solve the conflict first by editing one file(s) that conflicted with another commit.
If you're not sure, please contact your lead.

After the conflict was solved, now we can push it to remote branch

```shell
git push origin [new_branch_name]
```

