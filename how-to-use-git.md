# **Git is your friend !**
![github logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
1. [What is git ?](https://github.com/ComteHerrapait/music-reader/wiki/how-to-use-git#1-what-is-git-)
2. [github.com](https://github.com/ComteHerrapait/music-reader/wiki/how-to-use-git#2-githubcom)
3. [Github Desktop](https://github.com/ComteHerrapait/music-reader/wiki/how-to-use-git#3-github-desktop)
4. Sumary : day to day use

## 1. What is git ?
Github is an implemention of git, a version control program. Git can be used in command line interface, but also through different graphic interfaces.
### important terminology : 
* **Repository** (aka _repo_) : is a project, it contains the code and much more. All participants are called collaborators.
* **Branch** : is a place where you put your code, it can be viewed and used by all collaborators. A Repository can contain multiple branches and the main one is called "master". The branches are isolated one from the others, changes made to one do not affect the others. It is recommanded that each feature is developped on its own branch before merging it to the master branch.
* **Commit** : is what we call a modification to the content of a branch. The commit contains the changes you made to the code, a title to describe what you did (please use something clear), and a description (optional) if you have more to say. A commit is definitive, but can be reverted if necessary. Before commiting your changes you must elect which ones will be included in your commit, this is called **staging**, staged changes will be inluded in your commit, unstaged changes won't.
* **push / pull** : are actions to synchronise your computer with the git server (origin). Pull is used to get the state of the server and apply it to your machine. Push sends your work to server, a pull must be executed first to check if you are up to date. **Fetch** is also used to check the differences between your machine and the server
* **Merge** : is the process used to apply the progress made on a branch to another. During this process conflicts can appear, for example if the code on each branch has been modified on the same line, you will have to choose which version of the line you wish to destroy and which remains (in some cases you may want to keep both versions, it is possible). Note that the conflict system is sensitive, and the conflict is often easily resolved.
* **Pull Requests** : is a process used to merge branches in a safer manner. A pull request needs to be reviewed by another collaborator, this prevents pushing mistakes on the main branch by having a fresh pair of eyes read it.

## 2. github.com
GitHub.com offers services beyond the simple use of git. First note that there is no practical limitation to the size of a repository.
Upon opening github.com, you'll find this side bar on the left of the page :  
![sidebar home](https://github.com/ComteHerrapait/music-reader/blob/master/resources/wiki-images/capture3.png)  
(the logo on the left of the repository name indicate if it is public or private)  

By clicking on the repository name you will see this :  
![tabs in repository](https://github.com/ComteHerrapait/music-reader/blob/master/resources/wiki-images/capture1.png)  
* **Code** contains the code, with the file readme.md displayed at the bottom. Note that documentation on github is written using [Markdown (md)](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
![code overview](https://github.com/ComteHerrapait/music-reader/blob/master/resources/wiki-images/capture2.png)  
* **Issues** are tickets opened by anyone and managed by the collaborators. They represent tasks, features to add, bugs to fix etc
* **Pull Request** contains the list of pull requests, the open ones need to be reviewed before merging.
* **Actions** this tab is for automations of processes on the repository.
* **Projects** this contains projects board, which are essentially post-it boards for agile project management. You should find a basic kanban board for our project. Those board can be automated to use the issues as task.
* **Wiki** The project wiki is used to store further documetation that did not fit in the readme.md
* **Security** Is the Security status of the repo, and what you should do to improve it
* **Insights** Is a statistics page about the project, who participate the most, when, etc...
* **Settings** repository settings
  
NOTE : If all you want to do is contribute, you should not have to open this website (exept for Pull Requests), everything can be done from the GitHub Desktop app (read the following chapter.
  
## 3. GitHub Desktop
First, download the application [here](https://desktop.github.com/)  
Then click on **Current Repository** (or use ctrl+T), you will see a list the repository locally available on your machine.  
By clicking add you will be able to download a new repo : 
* Clone Repository : download a repository you already are part of on github.com (it should be displayed [here](github.com))
* Create New Repository : start from scratch with an empty repository
* Add Existing Repository : use a repository already downloaded on your disk
Here you will want to clone **music-reader**  
Go ahead and chose it from the list, you can also change the path where it will be dowloaded on your disk. You should see this interface :  
![desktop app](https://github.com/ComteHerrapait/music-reader/blob/master/resources/wiki-images/capture4.png)  
On this interface you can change the branch you work on and fetch/push in the top bar.  
The changes you made in the files will also appear. And You can write your commit message in the bottom-left corner.

## 4. Sumary : day to day use
Once you cloned the repository, there is not much to do when working :  
* Remember the order : Fetch -> Commit -> Push
* Commit often to save your work, push when you are sure of yourself (commit are reversible until pushed)
* Always check the branch you are in (you don't want to mess with your friend's code)
* Don't merge your branch into the master without a pull-request
* It is not useful to save your work on your computer by copying your folder, github manages it for you
* If you want to try something, create a branch (it's free !) you can always delete it afterward (check twice, don't delete your friend's branch)
* Do **NOT** hesitate to ask questions, git is a **COLLABORATION** tool 😉 