git config --global/--local  --list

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

4.git detached head status

***

that mean the header is locate on a commit, not referenced to branch
you still can do any commit, but try any checkout branch will lose the the commit
so commonly make a new branch to reference the head
$ git checkout -b foo   (1)
$ git branch foo        (2)
$ git tag foo           (3)
https://git-scm.com/docs/git-checkout

5.quick roll back a file
git checkout <hash head> path to file
git commit -a
git push origin local:remote

6.git conflict solve
--list all conflicts
 git diff --name-only --diff-filter=U
---handle it on text editor like eclipse
---solve the conflict git
git add pathtofile
