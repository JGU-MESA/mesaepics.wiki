1. Switch to the master branch and merge your branch to master branch
> git checkout master

> git merge YOUR BRANCH

If you get merge conflicts, something like

         Auto-merging ...

         CONFLICT (content): Merge conflict in ...

         Automatic merge failed; fix conflicts and then commit the result.

2. Check merge conflict

> git status

You will see conflict message, something like:

         On branch master_

         Your branch is ahead of 'origin/master' by 1 commit.
        
         (use "git push" to publish your local commits)

         You have unmerged paths.

         (fix conflicts and run "git commit")

        (use "git merge --abort" to abort the merge)

        Changes to be committed:

        new file:   ...

        Unmerged paths:

        (use "git add <file>..." to mark resolution)

        both modified:   ...


 