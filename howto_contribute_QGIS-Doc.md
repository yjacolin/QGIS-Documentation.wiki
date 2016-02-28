# How-to contribute to QGIS-Documentation easily

## QGIS-Documentation Clone

First you need to clone the QGIS-Documentation into your github account. Go to 
the [QGIS-Documentation repository](https://github.com/qgis/QGIS-Documentation) 
page and click on the **Fork** button.

Few secondes later, in your github account you can find your QGIS-Documentation 
clone (Here an example in my account [https://github.com/yjacolin/QGIS-Documentation](https://github.com/yjacolin/QGIS-Documentation)).

## Local repository

Now you are ready to get a local clone of **your** QGIS-Documentation repository:
```
$ cd ~/Documents/Development/QGIS/
$ git clone git@github.com:yjacolin/QGIS-Documentation.git
```
The former command line examepl are for my local QGIS-Documentation repository. 
You should adapt both the path and the repository URL.

Check it:
```
$ git remote -v
origin  git@github.com:yjacolin/QGIS-Documentation.git (fetch)
origin  git@github.com:yjacolin/QGIS-Documentation.git (push)
$ git branch
* master
```

* *origin* is the name of the remote repository of your QGIS-Documentation 
  repository.
* *master* is the default main branch. You should never use it to contribute! 
  Never!

You can start to work here but in the long terme process you will get a lot of 
issue when you will push your contribution (called Pull Request in github 
process) as the master branch of the QGIS-Documentation repository will diverge 
from your local/remote repository.

## Add another remote repository

To avoid problems in the futur, add a new remote repository in your local 
repository. This new remote repository is the QGIS-Documentation repository from 
QGIS project:
```
$ git remote add upstream git@github.com:qgis/QGIS-Documentation.git 
$ git remote -v
origin  git@github.com:yjacolin/QGIS-Documentation.git (fetch)
origin  git@github.com:yjacolin/QGIS-Documentation.git (push)
upstream        git@github.com:qgis/QGIS-Documentation.git (fetch)
upstream        git@github.com:qgis/QGIS-Documentation.git (push)
```
So now you have the choice between two remote repository:

* *origin* to push your local branch in **your** remote repository
* *upstream* to merge (if you have right to do so) your contribution to the 
  official one OR to update your master branch to local repository from the 
  master branch of the official repository.

**Note:** *upstream* is just a label, a king of standard name but you can call *
it as you want.

## Update your master branch

Before working on a new contribution, you should always update your local master 
branch in your local repository. Just run this command line:
```
$ git checkout master # switch to master branch (it is easy to forget this step!)
$ git fetch upstream  # get "information" from upstream repository (aka 
  QGIS-Documentation's QGIS repository)
$ git merge upstream/master # merge update from upstram/master to the current 
  local branch (which should be master, see step 1)
$ gut push origin master # update **your** remote repository
```

Now we have a local and remote repository which are both up to date with 
QGIS-Documentation from QGIS organisation. You can start to work on your 
contribution.

## Contribute to QGIS

Always work on a branch! Always!
```
$ git checkout -b myNewBranch # checkout means go to the branch and -b flag 
  creates a new branch if needed
$ git branch
master
* myNewBranch # * means the current branch
$ vim myFile # here edit your contribution
$ git add myFile
$ git commit
$ git push origin myNewBranch
```

Few words about commit/push commands:

* try to commit only one contribution (atomic change)
* try to explain carefully what you change in the title of your commit and in 
  the description. The first line is a title and should start by an upper case 
  letter and have 80 caracters length, don't end with a ".". Be concise.
  You description could be longer, end with a . and you can give much more details.
* use a # with a number to refer to an issue. Prefix with *Fix* if you fix the 
  ticket: your commit will close the ticket ;)

Now you can go to your github repository and create a Pull Request (PR). Check 
to create a PR from your branch to the master branch of the official 
QGIS-Documentation repository

## Clean-up your local and remote repository

After your PR has been merge into the official QGIS-Documentation, you car 
delete your branch. If you work a lot this way, in few week you will get a lot 
of unuseful branch. So keep your repository clean this way:

```
$ git branch -d myNewBranch # delete local branch
$ git push origin :myNewBranch # push nothing to your myNewBranch in your 
  remote repository (ie remove your remote branch).
``` 
And do not forget to update your master branch in your local repository!

