To be done

git status

git pull

git checkout -b tools_static_page

git push -u origin tools_static_page

git branch -a

git stash apply

git add . 

git add --all app/views/static_pages/petro.html.slim 

git commit -m "used technonologies page"

git log

git push tools_static_page

git push

git commit -am "tools updated"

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