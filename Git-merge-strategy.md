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

3. Open your favorite text editor, such as Vim, and navigate to the file that has merge conflicts.
4. To see the beginning of the merge conflict in your file, search the file for the conflict marker <<<<<<<. When you open the file in your text editor, you'll see the changes from the HEAD or base branch after the line <<<<<<< HEAD. Next, you'll see =======, which divides your changes from the changes in the other branch, followed by >>>>>>> BRANCH-NAME. In the following example, one person wrote "use git!" in the base or HEAD branch and another person wrote "Git is a powerful tool." in the compare branch or branch-a.
 
        If you work for MESA epics and CSS, please

        <<<<<<< HEAD

        use git!

        =======

        Git is a powerful tool.

        >>>>>>> branch-a

5. Decide if you want to keep only your branch's changes, keep only the other branch's changes, or make a brand new change, which may incorporate changes from both branches. Delete the conflict markers <<<<<<<, =======, >>>>>>> and make the changes you want in the final merge. 

5.1 If you want to keep only your branch's changes

> git merge --strategy-option theirs YOUR BRANCH

5.2 If you want to keep master branch's changes

> git merge --strategy-option ours YOUR BRANCH

6. Add your changes and Commit your changes with a comment.

> git add 

> git commit -m ""

> git merge master