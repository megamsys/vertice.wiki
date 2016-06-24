** Note: `$` represents your terminal **

## Clone a repo

    $ git clone https://github.com/megamsys/nilavu.git

## Working on a fix

### Step 1: Fork and Clone your repo

This is needed when you want to make a change and send us a pull request.

[Fork a repo - documentation in Github](https://help.github.com/articles/fork-a-repo/)


    $ git clone https://github.com/<yourrepo>/nilavu.git

### Step 2: Commit your fix

* After you are done with your stuff in branch x.0. 

* The master branch shall point to the latest release stable (1.0..2.0..3.0...n.0)

* Create the branch on your local machine and switch in this branch :

      $ git checkout -b <name_of_your_new_branch>

*  Push the branch on github 

      $ git push master <name_of_your_new_branch>

Every developer will work on 1.5 or n.0 branch

## Fetch and merge code from origin

As you work on your local copy pretty soon you will find your budding hacking commits. You update your repo to the latest

      $ git fetch origin <name_of_your_branch>
    
      $ git merge origin/master  <name_of_your_branch>