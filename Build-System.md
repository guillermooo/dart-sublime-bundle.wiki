Regular build system tasks work through the built-in build system facilities
in Sublime Text. Because of the way these facilities work, you will need to
set your `$PATH` environment variable to point to the Dart SDK's *bin*
directory before using the regular build system.

You can manually change the current build system in the main menu:
**Tools → Build System**. If you select **Dart**, a few build tasks will
become available.

#### Using Build Tasks

There is no default build task when using the regular build system for Dart.
You can find all available tasks using the command palette and searching for
'Build: Dart: '.


### Related Key Bindings

Key Sequence | Function
------------ | --------------------------------------------------------------------
<kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>.</kbd>, <kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>.</kbd> | Shows *Build: Dart: \** commands in the command palette.