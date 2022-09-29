Chinese version of [使用 Xcode 调试 wgpu 程序](https://jinleili.github.io/learn-wgpu-zh/integration-and-debugging/ios/#xcode-%E4%B8%8E-metal)

First we'll start by opening Xcode and creating a new project using the menu or "Create a new Xcode project" in the startup dialog.

![Xcode Startup Dialog](img/xcode-new-project.png "Xcode Startup Dialog")

Select "External Build System" as the project type.

![Xcode Project Type](img/xcode-project-type.png "Xcode Project Type")

Choose which build tool to use in the "Build Tool" field. This will be called whenever we build in Xcode.

We can write our `cargo` build command here if we'd like Xcode to run it, but we could also skip the build step to avoid Xcode building the project for us.

It's possible to skip the build step by specifying our build command as `ls`, `echo`, or anything else that exits successfully (note: `:` doesn't appear to work here).

The rest of the fields don't actually matter to us, so we can put any values there.

![Xcode Build Tool](img/xcode-build-tool.png "Xcode Build Tool")

Click on the project name and then click "Edit Scheme".

![Xcode Edit Scheme](img/xcode-edit-scheme.png "Xcode Edit Scheme")

Under the "Options" tab we can choose the level of validation for Metal and whether to enable GPU frame capture.

![Xcode Scheme Options](img/xcode-scheme-options.png "Xcode Scheme Options")

Under the "Arguments" tab we'll choose which executable to run. We want this to be the binary created by `cargo`. We'll select "Other" and then find the binary in the target directory.

![Xcode Scheme Arguments](img/xcode-scheme-arguments.png "Xcode Scheme Arguments")

![Xcode Select Binary](img/xcode-select-binary.png "Xcode Select Binary")

Next we'll click the play button to run our binary and attach Xcode to it.

![Xcode Play Button](img/xcode-play-button.png "Xcode Play Button")

Now we should see our application running and some output telling us that Metal validation has been enabled.

![Xcode Attached](img/xcode-attached.png "Xcode Attached")

To start a GPU capture, click the camera button while Xcode is attached to our running application.

![Xcode Start Capture](img/xcode-start-capture.png "Xcode Start Capture")

After a frame has been captured, we will be able to use all the regular Metal tools (e.g. shader debugging, GPU statistics, etc.).
