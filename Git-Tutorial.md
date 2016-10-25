# Git handling
## Clone repository
To clone the repository, using the command clone like this

`$ git clone https://github.com/Kero76/SmartLogger.git`

## Add new files on repository
To add files on the repo, using these commands 
* `$ git add [filename | folder/ | .]`
* `$ git commit -m "short message about modifications`
* `$ git push`

The first command `add` prepared files to upload on the repository.

The second command send a message on git history. This message corresponding to the modifications made on source code. So, it recommand to use short message with main features added or modified.

The third command send the files on distant repository.

## Retrieve modifications from working branch
To retrieve modifications from current working branch, using this command

`$ git push`

## Create branch or change branch.
### Branch creation
To create new branch, you can use differents commands

* `$ git branch name_of_new_branch` and `$ git checkout name_of_the_new_branch` 
* `$ git checkout -b name_of_the_new_branch`

I recommand to use the second command. In fact, `checkout -b ` create new branch and place the current work cursor directly on the new branch.

### Branch changing
To change the current branch, use this command 

`$ git checkout branch_name`

## Others commands
### See git log.
To see the git log, you can use this command 

`$ git log` 

The log use for see the modification of the current branch. It can use when people work on the same branch and modifie the same files.

### See status
To see the files modified or prepared to send it on distant repository or the branch where are you, you can use the command

`$ git status`