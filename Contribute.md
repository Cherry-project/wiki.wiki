# How to Contribute?

1. <a href="#user-content-sync">Synchronization process</a>
1. <a href="#user-content-process">Main Process</a>
1. <a href="#user-content-tuto">Git Tutorial</a>

***
<a id="user-content-sync"></a>
## Synchronization process : 

### _Initial task_
* Both development teams must gather and merge their code for the **controller** and the **robot** sub-projects

### _Init local repository_
* Both development teams should fork the **controller** and the **robot** sub-projects into one repository
<br/>This repository will act as a team-specific _master_

***
<a id="user-content-process"></a>
## Main Process
### Daily work
* Both development teams work on their forked sub-projects (branch, pull, commit push, merge, _etc._) ;
* Developing a new feature often means creating a new branch ;
* Once development and tests are done, one should merge their work on the forked sub-projects.

### Merging
* The sprint review is the time for the product owner to validate the added features ;
* The team that developed the validated feature must do a push request toward the Cherry-project GitHub ; 
* The PRIMA team will accept the push request ;
* The team that did the push request must assist the PRIMA team in case merging generate conflicts.

<a id="user-content-tuto"></a>
## Git Branch Tuto [Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
- It's easier and safe to branch only on your local and merge on local. And don't push your branch on remote github.

***
### Create your branch for commit on a specific directory
- Example I want to commit on server
- `git branch server`
- `git checkout server`
- `git push -u origin server` to push a new branch on the server

### Push your local branch 'server' on the remote branch 'server
- `git checkout server`
- `git push origin server`
- !!!! Do not do `git push` on your branch !!!!  
- Il faut absolument séparer les push de chaque branche local et remote

### Fetch a branch created by your colleague
- `git fetch <remote> <rbranch>:<lbranch> `
- `git checkout <lbranch>`
- remmote for origin
- rbranch for remote branch
- lbranch for local branch

### Merge your branch
- `git checkout master`
- `git pull origin master`
- `git merge server`
- `git push origin master`

### Supprimer une branch
- Remotly `git push origin --delete server`
- Localy `git branch -d server`
