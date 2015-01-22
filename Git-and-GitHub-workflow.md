### Commit some changes

git add . 

git add --all path/to/deleted/file

git commit -m " commit message "

git log

git push

### Start new branch

https://www.dropbox.com/s/vshmporg7wfkwe0/git_create_branch_and_work.avi?dl=0

git checkout master

git status

git pull

git checkout -b new_branch_name

git push -u origin new_branch_name

### Easy rebase

https://www.dropbox.com/s/u8fhzuwzeg23mie/git_when_feature_is_ready.avi?dl=0

git status

git checkout master

git pull

git status

git checkout your_branch_name

git rebase master -i

git push origin your_branch_name -f

### Uneasy rebase

https://www.dropbox.com/s/9l68oxxxs85r87w/git_painful_rebase.avi?dl=0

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