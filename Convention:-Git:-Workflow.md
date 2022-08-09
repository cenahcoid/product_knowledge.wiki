# Git Workflow
There are several git workflow used by Cipta Esensi Merenah on each projects.

##  Developer Workflow Outline

At Cenah, all developer should be follow this flow for doing their work.
![cenah-coding-workflow](https://user-images.githubusercontent.com/90173920/183684620-ec3a732b-1b7f-4bc5-8fc3-24b6de6d8269.png)


## Workflow number 1
All commits are on `master` or `main` branch on the same repository with corresponding commit message. This repository codes should not out from the current repository (e.g: Like using fork). The commit message that allowed on this workflow are:
- `FEAT: ...message...` for creating new feature.
- `DROP: ...message...` for deleting or removing feature.
- `BCKP: ...message...` for backuping new data, such as SQL file(s) or configuration file(s).
- `ENHC: ...message...` for enhancement to feature that currently working on.
- `FIX: ...message...` for fixing bug, this commit message usually following by issue ID. Example `FIX: #3` where #3 is issue ID.
- `DOCS: ...message...` for updating the documentation such as `readme.md` etc.
- `UPGD: ...message...` for upgrading core framework or library that needed to upgrade.
- `UPDT: ...message...` for adding or updating configuration file(s).

The main goals of this workflow is determining the smallest work process that marked by commit message.

## Workflow number 2
All commits are on **each development branch** but on same repositories. The commit message rules are same as _Workflow number 1_. On this workflow each developer(s) should create `Pull Request` (PR) for merging process into `master` or `main` branch. After each completion of development, developer have to full fill step by step guide for reproducing the codes that want to be merge. And then after that, Code reviewer(s) or Tester(s) should pulling out the repository to their local environment development and do the test that given on PR comment or message. PR should be merged after testing process are completed.

The minimum requirement(s) of this PR testing is make sure the codes is no error while running on local environment.

## Branching Guide
Please read carefully the issue that you want to solved or assigned to you, then identify the ID. After that, you can create branch in your local repositories with name: `ISSUE-ID` (e.g) ISSUE-9. If on the issue has the subtask, you have to add the number of subtask as well. Here is the format `ISSUE-ID-SUBTASKNUMBER` (e.g) ISSUE-9-1.

## Pull Request (PR) Guide
After create branch, you can merge to main or master branch by using pull request feature and named it exactly same with **branch name**.

### Example PR Test Message
Here is the example for PR Test Message:

```
Step to reproduce:
- [ ] 1. git fetch origin [NAMA_BRANCH]/[NAMA_BRANCH]
- [ ] 2. git checkout [NAMA_BRANCH]
- [ ] 3. login to admin
- [ ] 4. open menu ERP Master / Perusahaan
- [ ] 5. Click Tombol `Baru`
- [ ] 6. Fill the form
- [ ] 7. click `Simpan` button
- [ ] 8. New data should be added, and page should back to home
- [ ] 9. Click on each column should be sorted
- [ ] 10. Click on row data, should popup menu option
- [ ] 11. click on detail should redirect to detail page
- [ ] 12. click on delete should deleted the corresponding data
- [ ] 13. click on edit should redirect to edit page
- [ ] 14. On edit page click `Simpan Perubahan` should save the changes and redirected to home module
Please checked it, if you already done the task and raise a comment if got an error by mentioning the PR creator.

```

## Workflow number 3
All commits are on each developer repositories. So, the developer(s) should be **fork** the repositories with only **private access** allowed. Merging to master branch on main repository using `Pull Request` method. But, only one commit message that allowed before merging to master. So developer have to `squash` or `cherry pick` the commits into a single commit. The commit message are related to single issue that requested by reporter.

The main goals of this workflow is make the commit message only related to single issue.


Back to [Convention](https://github.com/cenahcoid/product_knowledge/wiki/Convention).