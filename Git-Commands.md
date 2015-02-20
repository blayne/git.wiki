### Initialize a directory

    git init

### Get the status

    git status

### See the commit log

    git log

    git log --summary

### Add all files in the current directory

    git add --all .

    git add -A .

    git add '*.txt'

### Remove a file from the given directory (in a particular branch)

    git rm '*.txt'

### Remove all folders and files recursively from the given directory (in a particular branch)

    git rm -r <directory>

### Remove a file from the staging area (unstage it)

    git reset <filename>

### Removing all changes to a particular file since the last commit

    git checkout -- octocat.txt

### Commit with a message

    git commit -a -v -m "Message"

**a**: auto-removes deleted files  
**v**: verbose  
**m**: a message is to follow

### Show a diff of a given commit

  git show <SHA of commit>

### Pull updates

    git pull

### Push changes in current branch

    git push origin <branch>

### List all branches

    git branch

### Create a new branch

    git branch <new-branch>

### Switch to (checkout) a branch

    git checkout <branch>

### Create and checkout a branch at the same time

    git checkout -b <branch>

### Delete a branch

    git branch -d <branch>

You can't delete a branch that hasn't been merged. You can add the --force (-f) option or use -D which combines -d and -f.

    git branch -d -f <branch>

    git branch -D <branch>

### Merge a branch into your current branch

    git merge <branch>

### Add a remote repository relationship to this local repository

    git remote add origin <git link; eg. https://github.com/try-git/try_git.git>

## Pushing and Pulling

The name of the remote is origin and the default local branch name is master. Git doesn't care what you name your remotes, but it's typical to name your main one origin. The -u tells Git to remember the parameters, so that next time we can simply run git push and Git will know what to do.

    git push -u origin master

After some time has passed, changes may have been pushed to the remote by other people. To sync the changes, issue a pull.

    git pull origin master

Diff the changes on the remote with the local repo. HEAD is a pointer to your position within all of your commits. By default, HEAD points to your last commit.

    git diff HEAD

To see changes to the files that have been staged:

    git diff --staged 

### Stashing

**git stash**: Sometimes when you go to pull you may have changes you don't want to commit just yet. One option you have, other than committing, is to stash the changes.

Use the command 'git stash' to stash your changes, and 'git stash apply' to re-apply your changes after your pull.

### Staging and Committing

Keep related changes within the same commit.

**Staging Area**: A place where we can group files together before we "commit" them to Git.  
**Commit**: A "commit" is a snapshot of our repository. This way if we ever need to look back at the changes we've made (or if someone else does), we will see a nice timeline of all changes.

### File States

**staged**: Files are ready to be committed.  
**unstaged**: Files with changes that have not been prepared to be commited.  
**untracked**: Files aren't tracked by Git yet. This usually indicates a newly created file.  
**deleted**: File has been deleted and is waiting to be removed from Git.

### Learning more about Git

**Git documentation**: http://git-scm.com/docs  
**Pro Git book, by Scott Chacon**: http://git-scm.com/book  
**help.github**: https://help.github.com/