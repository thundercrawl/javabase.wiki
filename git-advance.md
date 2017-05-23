1.revert last commit
 git commit -m "Something terribly misguided"              (1)
$ git reset HEAD~                                           (2)
<< edit files as necessary >>                               (3)
$ git add ...                                               (4)
$ git commit -c ORIG_HEAD 
This is what you want to undo
This leaves your working tree (the state of your files on disk) unchanged but undoes the commit and leaves the changes you committed unstaged 

(so they'll appear as "Changes not staged for commit" in git status and you'll need to add them again before committing). If you only want to 

add more changes to the previous commit, or change the commit message1, you could use git reset --soft HEAD~ instead, which is like git reset 

HEAD~ but leaves your existing changes staged.
Make corrections to working tree files.
git add anything that you want to include in your new commit.
Commit the changes, reusing the old commit message. reset copied the old head to .git/ORIG_HEAD; commit with -c ORIG_HEAD will open an 

editor, which initially contains the log message from the old commit and allows you to edit it. If you do not need to edit the message, you 

could use the -C option.

http://stackoverflow.com/questions/927358/how-to-undo-last-commits-in-git
2.git show conflicts
git diff --name-only --diff-filter=U

3. git remove changes

git reset --hard # removes staged and working directory changes
git clean -df
git checkout -- .


git clean removes all untracked files (warning: while it won't delete ignored files mentioned directly in .gitignore, it may delete ignored 

files residing in folders) and git checkout clears all unstaged changes.

4.show current head of sujjchange branch

git show-ref sujjChange #case sensitive

git show-ref --heads #list all headsgit

5.git show ignore files
git check-ignore *
git check-ignore -v *

gitignore maybe locate in the package directory
so should remove it by manually

6.get the current changes in a file
git diff pathto file


