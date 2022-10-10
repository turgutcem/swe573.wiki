## 1- What is git ?

Git is a **distributed version control system** . **Version control system** is a software/classes of softwares which manages changes to any sort of computer programs , documents or other sort of collection of information . **Distributed version control system** is a form of version control system that any change made in documents or codebase is mirrored on every client's computer,with a possibility of reaching the whole history of changes that are made.

Git is the world's most popular distributed version control system . 

## 2- How does git work? 

Suppose we have a **repository** ,that is , storage for maintaining softwares or some sort of data. This repository is used to contain a project . What git does is that it handles project's content in snapshots , one for each **commit**, and it knows how to apply changes and how to roll them back between 2 snapshots . Each commit is a save point between 2 versions , and git uses hashes to refer to commits . Hashes are unique and each of them points to a unique commit.(Git's hashing mechanism uses SHA-1 under the hood, but the encryption methodology is out of the scope of this research.) Using these hashes , git creates a history of commits structered as a **directed acyclic graph** , which is a tree-like structure where a node can have multiple parents.

There are 3 states which files belong to in each Git repository :
1. Working directory : Where modified files are not **tracked** yet .
2. Staging area: Where modified files are added to in order to commit them.
3. Committed files directory(git directory/repository): Where committed files 