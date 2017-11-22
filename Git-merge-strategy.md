1. Switch to the master branch and merge your branch to master branch
> git checkout master

> git merge YOUR BRANCH

If you get merge conflicts, something like

 "_Auto-merging ..._

 _CONFLICT (content): Merge conflict in ..._

 _Automatic merge failed; fix conflicts and then commit the result."_

2. Check merge conflict

> git status

You will see conflict message, something like:

         _On branch master_

         _Your branch is ahead of 'origin/master' by 1 commit._
        
         _(use "git push" to publish your local commits)_

         _You have unmerged paths._

         _(fix conflicts and run "git commit")_

        _(use "git merge --abort" to abort the merge)_


        _Changes to be committed:_

        _new file:   ..._

        _Unmerged paths:_

        _(use "git add <file>..." to mark resolution)_

        _both modified:   ..._


 