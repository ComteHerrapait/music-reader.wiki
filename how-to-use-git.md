# **Git is your friend !**
![github logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
1. What is git ?
2. github.com
3. GitHub Desktop

## 1. What is git ?
Github is an implemention of git, a version control program. Git can be used in command line interface, but also through different graphic interfaces.
### important terminology : 
* **Repository** : is a project, it contains the code and much more. All participants are called collaborators.
* **Branch** : is a place where you put your code, it can be viewed and used by all collaborators. A Repository can contain multiple branches and the main one is called "master". The branches are isolated one from the others, changes made to one do not affect the others. It is recommanded that each feature is developped on its own branch before merging it to the master branch.
* **Commit** : is what we call a modification to the content of a branch. The commit contains the changes you made to the code, a title to describe what you did (please use something clear), and a description (optional) if you have more to say. A commit is definitive, but can be reverted if necessary. Before commiting your changes you must elect which ones will be included in your commit, this is called **staging**, staged changes will be inluded in your commit, unstaged changes won't.
* **push / pull** : are actions to synchronise your computer with the git server (origin). Pull is used to get the state of the server and apply it to your machine. Push sends your work to server, a pull must be executed first to check if you are up to date. **Fetch** is also used to check the differences between your machine and the server
* **Merge** : is the process used to apply the progress made on a branch to another. During this process conflicts can appear, for example if the code on each branch has been modified on the same line, you will have to choose which version of the line you wish to destroy and which remains (in some cases you may want to keep both versions, it is possible). Note that the conflict system is sensitive, and the conflict is often easily resolved.
* **Pull Requests** : is a process used to merge branches in a safer manner. A pull request needs to be reviewed by another collaborator, this prevents pushing mistakes on the main branch by having a fresh pair of eyes read it.

## 2. github.com
GitHub.com offers services beyond the simple use of git. First note that there is no practical limitation to the size of a repository.
test image 1
![test](resources/wiki-images/capture1.png)

## 3. GitHub Desktop