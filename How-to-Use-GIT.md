# Setup
Download and install the Github visual client for [Mac](https://mac.github.com) or [Windows](https://windows.github.com).

When you first start the program, login with your personal Github account.

On the left, you will see your name and any organizations you're in. Click on **lunch-group** and you will see its repositories (this Repo is like a Depot in Perforce).

# Syncing
At the top of the app, near the left, you should see the word **master**. Leave this alone for now, but remember that it is the name of your Branch (like a Workspace in Perforce).

In the top right corner of the app you will see the **Sync** button. Whenever you are out of sync, or if you have submitted something, you must click this to sync up with the repo.

If this is your first time in the app, click Sync now to download the mainline of the project.

# Working
You should never actually do work in the **master** branch; it acts as a release branch where all committed changes will be merged. Instead, you will create your own Branch. For a more detailed explanation about why it's setup like so, [read this](http://nvie.com/posts/a-successful-git-branching-model/).

So, click on the master branch name at the top. In the text field, type a name for your new branch, like "dev-yourname" and hit Enter. The field should now have your new branch name selected. Any local changes you make now will safely go here and do not affect the master branch.

You can create as many branches as you want, where each might be for something different. Every time you switch back to another branch, it will be in the state you last left it (you may have to sync up).

# Submitting
First time? Before doing any actual work, verify that you understand the workflow. Right click on the repo name in the far left panel, monster-mobile, and select the option to View in Explorer. Then, add a new text file in the open directory with any name (ex: test.txt).

Go back to the Github app and wait a second for it to update. You should see the new file listed on the right, and an **Uncommitted Changes** dialog on the left. Type a short description for the change and hit the **Commit** button. After it processes, you will see an alert by the Sync button at the top. Click on **Sync** to publish your changes to Github.

To verify everything worked, go to the project on the Github site: [monster-mobile](https://github.com/lunch-group/monster-mobile). Your new file should **not** be listed on this page. Just above the list of files, you will see a drop down that says "branch: master" in it. Click on this and select the dev branch you created in the app. Now you _should_ see the new file listed.

Finally, if you want your changes to be reflected in the master build, you will have to Merge them. Go back to the github tool and switch to your branch. Right-click on the **monster-mobile** name on the left and select "Open in Git Shell". Then type in these commands to try to merge:
* git checkout master
* git merge yourbranchname
* git status

If you don't see the words _unmerged_ or _Conflict_ anywhere, you're all set. For more on this process and some tips on resolving conflicts, [click here](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).

It may be necessary to force the merge, which can be done with: **git merge branch -X ours**. If you already tried merging though, first you have to run: **git merge --abort**

UNRELIABLE MERGE METHOD: Warning, there is no easy way of resolving conflicts with this method. On github.com, above the list of files on the repository page, you will see a green button that says "Compare & pull request". Click it. At the top of the next page, you will see two drop downs with the name of two branches in them. You do not need to use them now, but note that the first is the To branch, and the other is the From branch. All you have to do is click the green button on the right that says "Create pull request". Any commit notes you already submitted will automatically be copied over. On the next page, near the middle, you should see another green button that says "Merge pull request". Click that, add any extra comments, and then click **Confirm merge**. If you switch back to the master branch, you should now see the new file there as well.

# Releases
http://git-scm.com/book/en/v2/Git-Basics-Tagging
https://help.github.com/articles/creating-releases/