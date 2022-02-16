Git takes a bit of practice to get used to, but it ultimately ensures you dont lose your work and that you can easily merge your work with others'.

**What is Git?**

Git is a tool for managing your software projects. It does this by keeping track of every change made to the project. Some terms to be familiar with:

* Repository: this is the project folder that the code lives in. 
* Version control: because git tracks all changes, it keeps track of different versions of your project.
* Github.com: Github is a cloud service that stores git repositories. Github is to git what Dropbox is to text documents.

There are 2 ways to use Git: a desktop client or the terminal (a.k.a. command line interface or CLI). The former offers a user friendly graphical UI while the later can only be used by typing git commands into the computer.

> NOTE: The terms 'CLI' and 'terminal' refer to the same thing: the command line prompt that you use to type commands into the computer.

## Install Git

First [install Git](https://git-scm.com/downloads). This will give you the following tools:

- Git
- Git GUI
- Git Bash (CLI)

This can be done in different ways depending on how you choose to use Git: desktop tool or CLI. Desktop tools include:

- Github Desktop
- Git GUI (comes packaged with Git on install)
- Git Kraken or Git Tower

These tools allow you to work with git without using the CLI. If you're using a Desktop tool, use one of the quick guides on how to use them.

## Git CLI Workflow

This guide will help you learn the basic git commands to download and update your copy of the project.

**Download the Project**

Also known as cloning the repository.

1. Visit the Github project.
1. Click the green button on the top right and copy and paste the HTTPS link.

> NOTE: If you're using Github Desktop, you also have the option to download the project from there instead.

![gh clone](https://imgur.com/NVC2lPc.jpg)

***

Once you've copied the HTTPS link, **open Git Bash** and type the following commands:

```
cd Documents
git clone PASTE/YOUR/HTTPS_OR_SSH/REPO/LINK/HERE
```

![git bash](https://imgur.com/TDocNqK.jpg)

Open your `Documents` folder and you should see the new project directory there. 

## Feature Branch Workflow

There are 2 rules: 

1. Never make changes to `master/main` branch
1. Never merge your own code.

Branches are a way to isolate the changes you want to make into their own little space so that you never have to worry that you're breaking anything for everyone else. Your changes can also be integrated with others' easily.

> NOTE: The default branch for a repository is either named `main` or `master`. It can vary, so check your teams project to see which one its using!

All commands below assume that you have Git Bash (or other terminal) open in the project root folder. You must be inside of the project root to run git commands. To get there, open Git Bash and type: `cd Documents/ProjectFolderNameHere`.

These are the commands you'll use most often:

* Create a branch: `git checkout -b feature/MY_BRANCH_NAME`
* Switch branches: `git checkout BRANCH_NAME`
* Download updates (pull): `git pull origin main`
* Upload your changes (push): `git push origin feature/MY_BRANCH_NAME`

## Getting Started

Now that you've got your tools and downloaded the project, it's time to get to work by creating a feature branch. 

First update the `master` branch to make sure you have the latest changes. Next, your workflow to get started should look like this:

```
git pull origin master
git checkout -b feature/MY_NEW_BRANCH_NAME
```

...and start coding :) Once you're done with all of your changes: 

```
git add .
git commit -m "Added a feature to control player movement."
git push origin feature/MY_NEW_BRANCH_NAME
```

**Pull Requests**

Now that you've pushed your branch to Github, go to the repository and create a pull request:

![create pr](https://imgur.com/lwG5r47.jpg)
***
![create pr](https://imgur.com/p6Vy4NM.jpg)

### How to Update a Feature Branch

Lets say you're already started work on a feature branch, but someone else has merged new changes into `master` that you want. How can you update your branch with the new changes from `master`?

* Save your current work on your feature branch
* Switch to `master`: `git checkout master`
* Download updates: `git pull origin master`
* Checkout your feature branch: `git checkout feature/myBranch`
* Add your changes on top of the updates: `git rebase master`
