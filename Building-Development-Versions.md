#### Activating the Development Build Systems

First, make sure **Tools → Build Systems → Run** is selected in the menu.

This will activate the development build systems specified in the *Dart
.sublime-project*. These build systems are different to the ones included in
*Support/Dart.build-system*. The second ones are meant for end-users, that is,
developers working on dart code.


#### A Word of Warning

Do not mix *Dart.sublime-package* and manually copied versions. It will cause
annoying subtle problems.


#### Building Versions Automatically

Press <kbd>F7</kbd>. A new *Dart.sublime-package* will be output to *./dist*
and copied to *\<Data\>/Installed Packages*.

**Note:** This package is distributed as a folder to users. By contrast, if
you create an automatic build as described in this section, you will end up
with a *Dart.sublime-package* file under *\<Data\>/Installed Packages*. Keep
this in mind while developing this package.

In particular, some commands that access resources in the package (such as
reading configuration files) may not work in your local setup, but still work
fine for end users (who'd have all files in a plain folder).

At the moment, this option for building versions exists solely for the package
developers' convenience.


#### Building Versions Manually

Copy the content of this repo's root to your *Packages/Dart* directory.