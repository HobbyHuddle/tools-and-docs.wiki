Git takes a bit of practice to get used to, but it ultimately ensures you dont lose your work and that you can easily merge your work with others'.

## Optional Tools

There are some git tools that can make your workflow a little bit more automated and easier. If you're not comfortable with the CLI (command line), you can give these a try:

- Github Desktop
- Git GUI (comes packaged with Git on install)
- Git Kraken or Git Tower

These tools allow you to work with git without using the CLI.

## Feature Branches

Branches are a way to isolate the changes you want to make into their own little space. Benefits:

* You never have to worry that you're breaking anything for everyone else
* You can experiment freely without consequence
* Your changes can be integrated with other changes easily

Use feature branches to submit changes to the project. There are 2 rules: 

1. Never make changes to `master/main` branch
1. Never merge your own code.

If you're using a git desktop tool (such as Git GUI, Github Desktop, Git Tower, etc), you'll have one-click buttons on a toolbar for the most common tasks. So you won't need to worry about using the CLI too much. 

Its possible that your git desktop tool has options to create branches, pull/push changes and many other things with the click of a button! So make sure to check there first before using the CLI. It should make your life easier.

> NOTE: The terms 'CLI' and 'terminal' refer to the same thing: the command line prompt that you use to type commands into the computer.

### How to download updates (pull)

* Navigate to the project folder root
* Make sure you're on the `main` branch
* `git pull origin main`

### How to upload updates (push)

* Navigate to the project folder root
* Make sure you're on the relevant branch that you want to upload
* `git push origin YOUR_BRANCH_NAME`

### How to create feature branches (checkout)

Even if you use a desktop tool, you'll still need to use the CLI to create new branches. However, if the branch already exists, you can monitor it from your preferred git desktop tool.

Before you create a branch, make sure you first update the `main` branch! You should also make sure there are no outstanding changes.

* Navigate to the project folder using your git desktop tool or file explorer.
* Right click the root folder and select the option for opening it in the terminal.
* `git pull origin main`  (to update your project first)
* `git checkout -b feature/myBranchName`
* Start coding!

Once you're done coding, save your changes and push your branch to the project repo. Then you can make a pull request (PR) so others can merge it:

* Find your branch in the drop down menu.
* Click the "Create Pull Request" button 

### How to Update a Feature Branch

Lets say you're already started work on a feature branch, but someone else has merged new changes into `main` that you want. How can you update your branch with the new changes from `main`?

* Navigate to the project folder.
* Checkout `main` branch and update it: `git pull origin main`
* Checkout your feature branch
* Rebase: `git rebase main`

If you're already on the feature branch, save all of your changes before you do the rebase! That way if things go bad, you can always roll the changes back and try again.