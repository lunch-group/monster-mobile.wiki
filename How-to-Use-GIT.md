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

# Submitting
x