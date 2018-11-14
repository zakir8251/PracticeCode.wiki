# **Handy Unix/Linux Shell commands**
### Find and Replace recursively in multiple files
`$find . -type f -exec sed -i 's/string1/string2/g' {} +`

# **GIT - Handy GIT commands**
* `git format-patch -<n> -o <path>` : Create individual patches of last n commits 
* `git reset --hard/soft <commit-id>` : reset to a particular commit
* `git reset --hard/soft HEAD~<n>`: get rid of last n commits
* `git fetch origin <branch_name>` : get a remote branch locally
* `git checkout <branch_name>`     : Switch to the branch
OR
* `git checkout --track origin/<remote_branch>` : Checkout a remote branch
* `git clone <remote repo url.git> -b <branch_name>` : Clone a remote repo's branch
* `git commit --amend :Edit last commit message` - local - not pushed to remote
* `git push --force-with-lease <remote branch>` :Edit last commit message - pushed to remote
* `git push -f origin last_known_good_commit SHA:branch_name` -Undo a commit pushed to remote
* `git cherry-pick -s recursive -Xtheirs <commit id>` : Take theirs in cherry-pick
* `git log --follow -p <filename>` : To see file history with changes in each commit
* `git diff --cached <filename>` :To see diff for staged files
* `git add -u` : Stage all modified and deleted files (not newly added files)
* `git reset` : unstage all 
### Add git branch in cmd prompt
In user profile ~/.bash_profile append the following line:-

`parse_git_branch() {`

     `git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'`

`}`

`export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $"`
### Get all checked out/touched files in all repos
`repo forall -pc "git diff --name-only" > all_touched_files.txt`
### Get all branches in all repos
`repo forall -pc "git branch" > all_branches.txt`
