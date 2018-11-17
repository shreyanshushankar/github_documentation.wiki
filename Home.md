# Welcome to the github Documentation wiki!

## Clonning into github repos

`git clone <your master-branch Url>`

`git clone https://github.com/shreyanshushankar/github_documentation.git`


## Setting up your global gitnub name and email
> `git config --global user.name "Your Name"` for Name

> `git config --global user.email "abc@gmail.com"` #for Email
## Creating a branch in github
> creating a branch which is not depends on any other branch execept `master`
use `git checkout master` and after that `git checkout -b your_branch_name`
## Creating stacked branches in github
**stack branches mean you have a branch like _pull transaction_ and you want to create another feature branch like _push transaction_ so _push transaction_ branch also requires the files of _pull transaction_**
> So for stacked branch just change your current branch to your base branch from which you requires all other file from that branch using this command
`git checkout your_base_branch`
after that from base branch you create another branch
`git checkout -b your_stacked_branch`


## Steps to Follow before doing any commit on github
> 1.  use command`git status` this will show you untracked files
> 2.  just add files one by one using command `git add your_filename_path`
> 3.  After adding necessary files just check the status again using `git status` and verify that all required files are added.
> 4.  If there is any file which are not required you can remove it by using command `git rm your_file_name`
