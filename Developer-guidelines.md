# Developer guidelines

This page tells you how to build the app from the source code, and other things you
need to know to contribute with source code.

## Building

To build this app from the source code, first you will need to download and install the [Android SDK Manager][sdk]. You can either download the stand-alone version or the version bundled with Android Studio. For more information about this step, please see the previous link. After the SDK has been installed, you can run the following commands to obtain the source code.

    git clone https://github.com/iSoron/uhabits.git
    cd uhabits
    git submodule update --init

At this point, you can open the project on Android Studio, and build it from there. If you would like to build the app from the command line, run:

    ./gradlew assembleDebug

The generated APK will be located in `app/build/outputs/apk/`. It can be
installed on the device through [adb][adb]:

    adb install app/build/outputs/apk/app-debug.apk

[sdk]: https://developer.android.com/sdk/installing/index.html?pkg=studio
[adb]: https://developer.android.com/tools/help/adb.html

## Pull requests

If you want to implement a missing feature or fix some bug, you should take the following steps. First, create a fork of this repository, by using the button `fork` on GitHub. This will give a personal copy of the main repository. Then, clone that repository to your development machine. You should clone the forked repository, and not the official one. After you implement the feature or fix the bug, commit the changes and push them to your repository. Finally, open your repository webpage on GitHub. A `pull request` button should appear. Click it and follow the instructions.

Even though a description is not required when creating a pull request, it is highly recommended that you write one. Try to explain, as clearly as you can, what issue are you trying to solve. If the solution is not trivial, try to explain roughly how does it work.

This repository uses the [git-flow branching model][gitflow]. Basically, there are two main branches, `dev` and `master`. All the development takes place in the `dev` branch. After all the new features have been implemented and tested, they are merged into the `master` branch and a new version of the app is released. Therefore, you should submit your pull requests against the dev branch.

## Features

Before you start developing a new feature for the app, it is strongly recommended that you search the Issue Tracker first. Maybe the feature has been discussed before, and maybe it has been decided that it falls outside of the scope of the app. If you do not find anything, then consider creating an issue yourself, to discuss the feature that you are proposing, and to let other developers know that there is someone working on it.

If you would like to contribute with something, but are out of ideas, there are usually several open issues on the Issue Tracker that you can pick to work on. Tasks that are easier to implement have the green label *small-task*.

[gitflow]: http://nvie.com/posts/a-successful-git-branching-model/
