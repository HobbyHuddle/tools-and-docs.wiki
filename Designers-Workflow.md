This overview only gives you a high level view of things to look out for while working. Links to specific guides and details will provide specific steps for specific tasks.

Designers includes anyone who must do work inside the game engine. For example, building new levels, programming, keyframe animation and other technical tasks are all designer tasks. When you work inside of the engine, you have to know how to use the project repository.

There are 2 steps to adding your work to the project:

1. Work on a feature branch, NOT the main/master branch 
1. Start a pull request

If you're not familiar with Git, this may sound strange to you. But no worries, you can [[learn how to use git|Git-Guide]] with our step-by-step guide. We strive to be beginner friendly, so if you need more help don't be shy to ask on the discord!

## Project Version and Settings

These are things that you shouldn't change without asking everyone working on the code base. The engine version and any project settings are very good examples of this. That's because changing these things re-configures the project. That can mean:

- triggering a team re-download of the engine
- conflicting settings (your changes require a certain config while everyone else is working in a different way)
- broken builds

**Using Third-party Mods and Tools**

Do not add tools into the project, even if they're free, without first talking to the project lead. Adding tools to the project means forcing everyone who works on it to own the tool and install it in order to work. 

However, you're welcome to use any local dev tools that you want, since they don't use project files. To use your own local tools: 

* create a new folder in the project root and name it `DevTools` 
* add anything you want to this folder; it will not be part of the project.

Remember: Dev tools shouldn't be imported into any scripts or modules that are part of the project. 

## Code Review

Any member of the team can review code! But there needs to be at least 1 review that approves the changes before your changes can be merged. Reviews are a good chance to:

- encourage your fellow team members!
- ask questions 
- spot code/work conflicts
- make sure the changes address the task

A review is actionable and specific. Focus on functionality. Our goal is to get the changes into the game sooner than later without unnecessary haggling.

We want to encourage feedback so any comments about the code should be made on the code -- use comments on the PR. To learn more about feature branches and pull requests [[check this out|Git-Guide]].

To approve a review:

![code review](https://imgur.com/8XJgmKB.jpg)

## Tips for a Smooth Workflow

We want to make sure that anyone can join a project and understand how to contribute. To make it easier, here's some guidelines.

🔹 **Small Changes**

Its easy to get carried away and write a ton of code. But large changes are very difficult to review and give feedback on. They're also hard to understand without extensive manual testing. You're more likely to be waiting around for someone to merge your code, which in turn can stop you from continuing to work.

Small changes are very easy to review and it makes getting feedback quick and simple. Anyone can read a small change within a few minutes and merge the code quickly.

🔹 **Focus on Function**

Sometimes we can lose sight of our ultimate goal: build a working game. Everyone has different ways of working and thinking, and those are our strengths!

When reviewing code and giving feedback, focus on functionality and making things work. 

🔹 **Consistency**

Conventions are very useful for communicating with other developers what your intentions are. However, they're not more important than making a working game. Once the team has settled on an approach, its a lot easier to stick with it so that its easier for others to contribute.

