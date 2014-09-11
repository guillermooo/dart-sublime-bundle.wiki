## Using Predefined Build Tasks

The Dart package for Sublime Text includes predefined build tasks for
Dart projects.


### Smart Build System

**This feature is under development. Please report any issues you may experience.
The documentation in this section may be inaccurate for your version of the
Dart package for Sublime Text.**

The Dart package for Sublime Text can detect the current file type and start
the most suitable build task automatically.

Before you can use the smart build system, you need to define the following
settings:

- `dart_dartium_path`
- `dart_user_browsers`

See the [Settings](Settings) section for more information.


#### Key Bindings

Key Sequence | Function
------------ | --------------------------------------------------------------------
<kbd>F7</kbd> | Runs the *primary* action for the file type.
<kbd>Ctrl</kbd>+<kbd>F7</kbd> | Runs the *secondary* action for the file type.


##### Primary Action

If the active file in Sublime Text is under the *web* directory of a Dart
project, the project will be served as Dart code via `pub serve` and Dartium
will be started (if present on the system).

If the active file is under the *bin* directory, it will be run as a script.

If the active file is under the *example* directory, it will be run either as
as a web app or as a script.

If the active file is *pubspec.yaml*, `pub get` is run. 


##### Secondary Action

If the active file in Sublime Text is under the *web* directory of a Dart
project, the project will be served via `pub serve` and a user-defined default
browser will be started (if defined in the User settings).

To change the default user-defined browser, you can edit the User settings
file manually or use the **Dart: Set Default User Browser** command available
from the command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>).

If the active file is under the *bin* directory, it will be run as a script
through the Observatory. Once the Observatory is running, you'll be able to
open it by pressing <kbd>F5</kbd> (or via the command palette, selecting
**Dart: Show Observatory (Server Apps)**).

If the active file is under the *example* directory, it will be run either as
as a web app or as a script.

If the active file is *pubspec.yaml*, multiple options will be shown.


---


### Regular Build System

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