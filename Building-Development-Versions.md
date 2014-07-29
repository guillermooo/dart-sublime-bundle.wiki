#### Activating the Development Build Systems

First, select **Tools → Build Systems → Run** from the menu.

This will activate the build systems specified in the *Dart.sublime-project*. These build systems are different to the ones included in *Support/Dart.build-system*. The second ones are meant for end-users, that is, developers working on dart code.


#### A Word of Warning

Do not mix *Dart.sublime-package* and manually copied versions. It may cause annoying subtle problems.

As a rule of thumb: If you want to run the tests, copy the files manually. Otherwise, use the provided build system task for building new versions.

In the future, it will be possible to build test-friendly versions using a build system task.


#### Building Versions Automatically

Press <kbd>F7</kbd>. A new *Dart.sublime-package* will be output to *./dist* and copied to *\<Data\>/Installed Packages*.


#### Building Versions Manually

**If you want to run the unit tests, this is the only method available at the moment.**

Copy the content of this repo's root to your *Packages/Dart* directory.