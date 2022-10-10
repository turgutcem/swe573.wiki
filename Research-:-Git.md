## 1- What is git ?

Git is a **distributed version control system** . **Version control system** is a software/classes of softwares which manages changes to any sort of computer programs , documents or other sort of collection of information . **Distributed version control system** is a form of version control system that any change made in documents or codebase is mirrored on every client's computer,with a possibility of reaching the whole history of changes that are made.

Git is the world's most popular distributed version control system . 

## 2- How does git work? 

Suppose we have a **repository** ,that is , storage for maintaining softwares or some sort of data. This repository is used to contain a project . What git does is that it handles project's content in snapshots , one for each **commit**, and it knows how to apply changes and how to roll them back between 2 snapshots . Each commit is a save point between 2 versions , and git uses hashes to refer to commits . Hashes are unique and each of them points to a unique commit.(Git's hashing mechanism uses SHA-1 under the hood, but the encryption methodology is out of the scope of this research.) Using these hashes , git creates a history of commits .

There are 3 states of git workflow :

1. Working directory : Where modified files are not **tracked** yet .
2. Staging area: Where modified files are added to in order to **commit** them.
3. Committed files directory(git directory/repository): Where committed files' snapshots are saved.

If we store versions of our files that are hosted on the internet, network etc. , then there is a 4th stage ,**remote repository** directly interacts with our local git repository(3rd state).


![Git-Architechture-Git-Tutorial-Edureka-2-768x720](https://user-images.githubusercontent.com/65088256/194920360-703f6e19-b041-4d92-854c-59986d9a2c0d.png)


## 3-Some useful git functions 

### 3.1- Staging 
Staging is to tell git to track changes that we've made,to do it , we should add file to the staging area which is mentioned above . Some useful commands are listed below : 
* Checking which files are tracked by git: `git status` 
* Adding a file to the staging area: `git add [filename]`
* Removing a file from the staging area `git rm --cached [filename]`

### 3.2- Commits 
A commit is a save point for the changes that are made . When we add files to the staging area , that means that they are ready to be committed. Some useful commands are listed below : 
* We can check which files are changed among the ones that git tracked with `git status`
* Then , we can commit the changes with a message with `git commit -m "commit message goes here!"`
* For checking commit history : `git log`
* Suppose that there are mistakes done in the last commit . Git allows us to revert this commit to a particular commit: `git revert [commit_ID]`
* Suppose there is a situation which we permanently want to go back to a certain point in the commit history . We can use : `git reset [commit_ID]` . This is a **DANGEROUS** command , especially when used with `--hard` flag , since it makes it impossible to bring unstaged files back . 

### 3.3- Forking
Forking is the operation makes it possible to copy of an existing repository that allows to change it without having bad side-effects to the original repository . The picture below describes how forking works : 

![how-forking-works](https://user-images.githubusercontent.com/65088256/194925704-8c552a55-e337-4365-a279-cb816a9805f9.png)

### 3.4- Branching and Merging
Branching makes it possible to work on a copy of the original file to make changes in an isolated environment without affecting the **master branch**.If everything works correct , it is possible to **merge** the changes into master branch.If something goes wrong , it is possible to delete the branch and the master branch will be still there without affected. Below is a useful diagram to see how branching occurs : 

![git-branching](https://user-images.githubusercontent.com/65088256/194929808-6cbc5f40-e095-4358-a40d-1dedbfc02bb8.png)

Some useful commands are listed below : 

* Create a new branch : `git branch [branch-name]`
* Show existing branches : `git branch -a`
* Switching to another branch : `git checkout [branch-name]`
* Switching to another branch which is not yet created , and will be created with this command : `git checkout -b (new_branch)(source_branch)`
* Merging another branch into current branch : `git merge [branch-name]`

**Important : Merging can be a headache , and there might be conflicts, one must also learn how to resolve different type of merge conflicts!**

### 3.5- Fetching,Pulling and Pushing
These operations are all used to interactions between local and remote repository .Fetching is the operation of retrieving metadata to compare 2 files,the one at remote and the other at local.Pulling also compare 2 files' metadata like fetching, but it also merges the remote repository into local repository.Pushing is the inverse of pulling , it allows us to share our changes and publish them into remote repository . Some useful commands are listed below : 

* Downloads all history from remote branches : `git fetch`
* `git pull` is a combination of `git fetch` and `git merge`
* Uploads all local branch commits to remote repository : `git push`

### 3.6- Rebasing
Rebase is like merge , but it gives you a clean commit history , which can be very important in large projects with pletahora of branches. Golden rule of rebase is to never rebase public history. The difference between merge and rebase can be seen the images below . The first diagram describes the merge operation , C5 is the merging commit . On the other hand , rebase takes C4 and apply it on top of C3 instead of holding the whole history of commits . 

![basic-rebase-2](https://user-images.githubusercontent.com/65088256/194935603-28dc8320-668f-44d2-8d23-ee4c14f70f8a.png)

![basic-rebase-3](https://user-images.githubusercontent.com/65088256/194935631-b776ea38-edaa-484a-914d-fc20e3967a4b.png)

So at this point , if `git checkout master` and `git merge experiment` commands are run , the master branch will point to the C4',which is different from the merging operation described above . Rebasing can be tricky , especially when there is a branch that is created from a feature branch , which makes rebase operations more complicated than it seems . One must be aware of rebasing until understand this function very very well . 

## 4-References

1. Very useful git and github cheat sheet : https://training.github.com/downloads/github-git-cheat-sheet/
2. Git for ages 4 and up(https://www.youtube.com/watch?v=1ffBJ4sVUb4) Extremely educative to understand the internals , especially the **directed acyclic graph** nature of branches, and pointers like HEAD.
3. A nice udemy course but not free : https://www.udemy.com/course/git-complete/
4. https://en.wikipedia.org/wiki/Git
5. https://en.wikipedia.org/wiki/Distributed_version_control




