1.delete a branch
***

git push origin(remote name)  --delete issue183(branch name)

2.add a branch
***


git push origin   origin/issue183:issue183 (local branch/remote branch)


3.roll back to your previous commit

***

git reset <headhash>
git add and commit
git push -f