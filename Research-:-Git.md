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


