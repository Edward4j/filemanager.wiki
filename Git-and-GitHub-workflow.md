To be done

### Commit some changes

git add . 

git add --all <path/to/deleted/file> 

git commit -m "<commit message>"

git log

git push

### Start new branch

git checkout master

git status

git pull

git checkout -b tools_static_page

git push -u origin tools_static_page

### Easy rebase

git status

git checkout master

git pull

git status

git checkout tools_static_page 

git rebase master -i

git push origin tools_static_page -f

### Uneasy rebase

git checkout master

git pull

git checkout master_ed
 
git rebase master -i

git status

git add Gemfile

git rebase --continue

git rebase --continue

git status

git add Gemfile.lock config/database.yml

git rebase --continue

git status

git push origin master_ed -f