## Using Predefined Build Tasks

The Dart package for Sublime Text includes a few predefined build tasks for
Dart projects. Let's see how to use them.

### Activating the Dart Build System

In the latest version of this package, the build system is set to 'Dart'
automatically when a Dart file becomes active. You can manually change the
current build system in the main menu: **Tools → Build System**.

###  Using Build Tasks

The default build task will run `dartjs` on the active file. The default
build task is run with <kbd>Ctrl</kbd>+<kbd>B</kbd> (<kbd>⌘</kbd>+<kbd>B</kbd>)
or <kbd>F7</kbd>.

You can browse other build tasks using the command palette and searching for
'Dart'.


#### Related Key Bindings

Key Sequence | Function
------------ | --------------------------------------------------------------------
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd>, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> | Shows *Build: Dart: \** commands in the command palette.