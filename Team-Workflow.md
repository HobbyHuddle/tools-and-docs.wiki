Our top goals are:

* support each other
* get/give feedback
* make working on the project as easy as possible
* minimize bugs

Collaborating on a code base is challenging! But we can make it easy with just a couple of simple rules.

[For tasks, check out the guide.](https://github.com/HobbyHuddle/tools-and-docs/wiki/The-Project-Board)

## How to Contribute

First make sure you have been added to the Github team or you won't be able to add anything! You can ask for access in Discord if you haven't already been invited.

### For Programmers and Level Designers

There are 2 steps to adding your work if you're working within the game engine (such as Unity, Godot or whichever we're using):

1. Do your work on a feature branch, NOT the main branch 
1. Create a pull request once you're done

### For Art and Sound

You should use the Google Drive to share all art work. The main goal is to share the current state of project work and that includes prototypes, drafts and finished work. By sharing the work at all stages, you can get feedback but this will also make it much easier for new people to pick up where you left off and understand what needs to be done next.

1. Add your works-in-progress to the `Art/Drafts` folder.
1. Share links to your work in discord to get feedback!
1. Place FINISHED assets to the `Art` folder in the relevant sub-folder if necessary.

Here's a breakdown of the folder structure for projects:

* `HobbyHuddle` is the shared Google Drive. It contains all of the projects (`ProjectRoot` represents the name of a given project). 
* `ProjectRoot/Art`: All art assets and relevant subfolders (such as `Art/Characters` or `Art/Environments`)
* `ProjectRoot/Art/Drafts`: store art work in its unfinished state. That includes prototypes, outlines and drafts.
* `ProjectRoot/Sound`: All sound assets and relevant subfolders (such as `Sound/SFX` or `Sound/Environments`)
* `ProjectRoot/Sound/Drafts`: store art work in its unfinished state. That includes prototypes and drafts.

We want to encourage feedback so at least 1 code review is required before any code is merged. To learn more about feature branches and pull requests [check this out](https://github.com/HobbyHuddle/tools-and-docs/wiki/Git-Guide).

## Project Version and Settings

These are things that you shouldn't change without asking the others working on the code base. The engine version and any project settings are very good examples of this. That's because changing these things re-configures the project. That can mean:

- triggering a team re-download of the engine
- conflicting settings (your changes require a certain config while everyone else is working in a different way)
- broken builds

If you find yourself in need of unique project settings, ask in discord first.

## Code Review

Any member of the team can review code! But there needs to be at least 1 review that approves of the changes before a PR can be merged. Reviews are a good chance to:

- ask questions 
- spot trouble early, such as maybe conflicts with work youre doing
- make sure the changes are whats been promised by the task
- encourage fellow team members!

A review is actionable and specific. Focus on functionality. Our goal is to get the changes into the game sooner than later. 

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