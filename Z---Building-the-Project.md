Build steps will differ a bit from engine to engine so always check the official docs of the tool.

## Unity

Unity provides a very basic build tool for most platforms. 

1. Open File > Build Settings ...
1. Select the desired platform.
1. Leave all default options
1. Click "Build and Run"

> Note that WebGL builds take a very long time, even for tiny projects. So close as many programs as possible and wait patiently for it to finish. I'm talking up to 15 minutes wait times for this so don't lose faith!

🧰 Super Unity Build Tool

Your project may provide this tool. It's usually much, much faster than the built-in build tool.

1. Open Window > Super Unity Build
1. There will be 2 errors by default in the panel.
1. Follow the description of the errors to correct them.

You can usually leave all the defaults in place. Also, all builds are local. You don't have to worry about them being pushed to the project repositories. 

## Sharing Builds

If you need to publish the builds for the rest of the team, you can upload them as project Releases.

1. Create a new git tag (from the relevant branch): `git tag -a v1.x.x -m "Beta build 1 or some other name you want here"
1. Push the tag: `git push origin v1.x.x`
1. Open Github project repo in your browser and click "Create new release" from the right sidebar.
1. Select the tag you want to release and any other information.
1. Profit.

You can also attach binaries and zip files with this release. For example, if you wanted to provide executables or web builds via zip files for this release, you can drag and drop them onto the form. To create them:

1. In your file browser, navigate to the project folder.
1. Open the `Build` folder
1. Right click the folder that you want to compress.
1. Select the option to compress it.

Once you're done, just drag and drop the folder into the Release form!