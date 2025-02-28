> Basic
* `git --version`<br/>
* `git help`<br/>
* `git config --list`<br/>
* `git config --global user.name "John Doe"`<br/>
* `git config --global user.email email@test.org`<br/>
> Local Repository Commands
* `git clone <url>` <br/>
* `git init` <br/><br/>
* `git add . ` -- move from untracked to staging area<br/>
* `git commit -m 'Initial Commit' ` -- commit from staging area to local git repository<br/>
* `git commit -a -m 'Initial Commit' ` -- add/commit in one shot<br/>
* `git status` -- high level changes of untracked vs staged vs committed<br/>
* `git status -s` -- super high level changes of untracked vs staged vs committed<br/>
* `git diff` -- detailed changes of untracked vs committed<br/>
* `git diff --staged` -- detailed changes of staged and committed<br/>
* `rm fileName.dat` -- removes file from tracking<br/>
* `git rm fileName.dat` -- removes file from tracking and add change reflected in the staging area<br/><br/>
* `git restore someFile.dat` -- reverts the change<br/>
* `git restore --staged someFile.dat` -- unstages the file, but keeps the changes<br/>
* `git log`<br/>
* `git commit --amend`-- use if forgot to stage items in prev commit - last commit gets squashed/combined <br/>

> Remote Commands
* `git remote -v` -- view info on remote servers. Note: git clone implicitly adds origin remote for you<br/>
* `git remote show origin` -- detailed remote / local repos view<br/>
* `git fetch` -- <br/>
* `git pull` -- git fetch + git merge i.e. get latest of all remotes + merge current<br/>
* `git pull origin <branch>` -- git fetch + git merge for a single branch<br/>
* `git push origin main` -- push to remote<br/>

> Tags
* `git tag -a v1.4 -m "my version 1.4"` -- create an annotated tag <br/>
* `git tag v1.5` -- create a lightweight tag <br/>
* `git tag -a v1.2 9fceb02` -- tag a particular commit <br/>
* `git tag` -- show all tags <br/> 
* `git show v1.5` -- show info on a particular tag <br/>
* `git push origin v1.5` -- tag need to be pushed to remote in a similar way <br/>

> Branching
* `git branch -a` <br/>
* `git checkout -b <new-branch-name>` <br/>







