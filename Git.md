What is Git and GitHub?
**Git**= is local repository.
**GitHub**= is remote repository.
Git is a tool and GitHub is the service to use it.

Check out master branch and create your own branch to write code.
Steps:
1. 1) **Create a Branch in Github**
1. 2) **pull branch by git command**
* `$ git pull origin DealsPageBranch`
* `$ git branch`     , here you will see that master branch selected
* `$ git checkout DealsPageBranch`
* `$ git branch`     , here you will see that your branch name selected/pointing
1. 3) **modify any file or added new file in to the project**,
* `$ git status`
* `$ git add src/main/java/com/qa/pages/DealsPage.java`
* `$ git status`   , it will show the green color that you added the file
* `$ git commit -m "added deals page code"`
* `$ git push origin DealsPageBranch`
1. 4) **create PULL request** ( after commit the code and push the code into the checkout branch).
   *  a) click "New pull request" in github repository.
   *  b) add the review comments for reviewer, like: added deals page code, added a constructor.
   *  c) click "Create pull request"
   *  d) reviewer will review and approve
   *  e) click "Merge pull request" 
*          i) Crate a merge commit
*         ii) Squash and merge
*        iii) Rebase and merge
   *  f) Click "Confirm merge"

Cloning remote repository. Navigate to the work-space where do you want to clone the project.
1. `git init` // git-init - Create an empty Git repository or reinitialize an existing one. 
1. `git clone https://github.com/libgit2/libgit2.git`// Clone the entire remote respository to local repository
To know the status of the files in each step.
1. `git status`
**Revert the changes in the local before staging the files.**
1. `git stash`
**List the commits**
* `git log` 
* `git log --oneline` ( Displays the commits in one line)
* `git log --graph` ( Displays the commits as a graph)
**Stage the changes**
1. `git add . `
1. `git add -A`
1. `git add *.java` ( Adds only java files)
**Commit the files in the local repository.**
* `git commit -m "my first change"`"my first change" - git commit message
**Stage and commit the files in a single command**
1. `git commit -a -m "my second change"`
**Push the changes to a remote repository**
1. `git push origin feature/add-landing-page`
"add-landing-page" - Name of the branch
**Fetching the changes/Branches to the local git repository**
1. `git fetch`
**Pulling the changes from the remote repository and merging to the local workspace**
1. `git pull`
**Pulling the changes from the master branch and merging to the local branch**
1. `git pull origin master`
Let's assume that currently you are working on branch called feature/add-landing-page
Switching between the branches ( If your workspace is master)
* `git checkout feature/add-main-page`
// switching back to maste branchgit checkout master
**Revert the committed changes.**
note: git revert can only be run at a commit level scope and has no file level functionality.
* `git revert f5c5cac0033439c17ebf905d4391dc0705dbd5f1`
Run git log first, it will display the list of committed changes then do the revert.f5c5cac0033439c17ebf905d4391dc0705dbd5f1 - each commit creates the unique commit id
**Reset the committed changes.**
* `git reset f5c5cac0033439c17ebf905d4391dc0705dbd5f1`
Run git log first, it will display the list of committed changes then do the reset.
`link: https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting`
Deleting local and remote branch
* `git branch -d branch_name`
* `git branch -D branch_name`
// Deleting local branch
* `git push <remote_name> --delete <branch_name>`
* `git push <remote_name> :<branch_name>`// Deleting remote branch


**Command	Scope	Common use cases**
* git reset	Commit-level	Discard commits in a private branch or throw away uncommitted changes
* git reset	File-level	Unstage a file
* git checkout	Commit-level	Switch between branches or inspect old snapshots
* git checkout	File-level	Discard changes in the working directory
* git revert	Commit-level	Undo commits in a public branch
* git revert	File-level	(N/A)
