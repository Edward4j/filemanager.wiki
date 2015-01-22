### Commit some changes

git add . 

git add --all path/to/deleted/file

git commit -m " commit message "

git log

git push

### Start new branch

git checkout master

git status

git pull

git checkout -b new_branch_name

git push -u origin new_branch_name

### Easy rebase

git status

git checkout master

git pull

git status

git checkout your_branch_name

git rebase master -i

git push origin your_branch_name -f

### Uneasy rebase

git checkout master

git pull

git checkout your_branch_name
 
git rebase master -i

git status

git add path/to_file/with_conflicts

git rebase --continue

git status

git add path/to_file/with_conflicts1 path/to_file/with_conflicts2

git rebase --continue

git status

git push origin your_branch_name -f