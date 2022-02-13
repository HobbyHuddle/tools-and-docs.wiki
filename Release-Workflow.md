Build steps will differ a bit from engine to engine so always check the official docs of the tool. Unless you're responsible for publishing the game, you don't have to worry about doing any of this.

However, if you're curious and want to practice these steps locally then follow the steps below.

## Unity Builtin Tool

Unity provides a very basic build tool for most platforms. All Hobby Huddle game projects are pre-configured via the Project Settings. So all you should have to do is click "Build". 

However, if you need to update your own local settings:

1. Open File > Build Settings ...
1. Select the desired platform. Unity will switch to it before building.
1. Leave all default options (unless you know what you're doing).
1. Click "Build and Run".

> Note that WebGL builds can take a very, very long time, even for tiny projects. So close as many programs as possible and wait patiently for it to finish. I'm talking up to 15 minutes wait times for this so don't lose faith!

## 🧰 Super Unity Build Tool
> https://github.com/superunitybuild/buildtool/blob/master/README.md

It's usually much, much faster to use this than the built-in build tool and highly recommended to use this to build the project instead. This tool allows you to create builds for multiple platforms at once with the click of a button.

1. Open Window > Super Unity Build
1. Click the green `Build` button at the very bottom of the inspector.

> NOTE: There might be 2 errors by default in the build panel. Follow the description of the errors to correct them.

You can usually leave all the defaults in place. Also, all builds are local. You don't have to worry about them being pushed to the project repositories. 

## Creating New Releases
> https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository

You can make builds available to download by creating tagged builds and releasing them with archives. To upload the archives as project releases:

1. Create a new git tag (from the relevant branch): `git tag -a v1.x.x -m "Release name here"`
1. Push the tag: `git push origin v1.x.x`
1. Open Github project repo in your browser and click "Create new release" from the right sidebar.
1. Select the tag you want to release and any other information.
1. Profit.

You should also attach any relevant binaries and archives for this release. For example, if you wanted to provide web builds via zip files for this release, you can drag and drop them onto the form. To create them:

1. In your file browser, navigate to the project folder.
1. Open the `Build` folder
1. Right click the folder that you want to compress.
1. Select the option to compress it.

Once you're done, just drag and drop the folder into the release form!

## Publishing to Itch.io
> https://itch.io/docs/butler/

Itch is amazing and makes this super easy with `butler`. Checkout the docs provided by Itch for a walk-thru. By using Butler, you can push any version of your game. It will upload web builds and even automatically create archives for download.

Otherwise, your project release workflow at this point hasn't changed:

- Run the build tool of your choice
- Use butler to push the game live to Itch.io