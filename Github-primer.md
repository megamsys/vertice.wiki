** Note: $ represents your terminal

## Clone a repo

    $ git clone https://github.com/megamsys/nilavu.git

## Fork and Clone your repo

This is needed when you want to make a change and send us a pull request.

[Fork a repo - documentation in Github](https://help.github.com/articles/fork-a-repo/)


    $ git clone https://github.com/<yourrepo>/nilavu.git

## Commit your fix

* After you are done with your stuff in branch x.0. 

* The master branch shall point to the latest release stable (1.0..2.0..3.0...n.0)

* Create the branch on your local machine and switch in this branch :

      $ git checkout -b <name_of_your_new_branch>

*  Push the branch on github 

      $ git push master <name_of_your_new_branch>

Every developer will work on 1.5 or n.0 branch