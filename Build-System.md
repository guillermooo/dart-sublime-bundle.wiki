## Using Predefined Build Tasks

The Dart package for Sublime Text includes a few predefined build tasks for
Dart projects. Let's see how to use them.


### Smart Build System

**This feature is under development**

The Dart package for Sublime Text can detect the current file type and *build*
the file.

#### Key Bindings

Key Sequence | Function
------------ | --------------------------------------------------------------------
<kbd>F7</kbd> | Runs the *primary* action for the file type.
<kbd>Ctrl</kbd>+<kbd>F7</kbd> | Runs the *secondary* action for the file type.

**Notes:** <kbd>F7</kbd> will do additional work in some situations. If the
active file in Sublime Text is under the *web* directory of a Dart project,
the project will be served via `pub serve` and Dartium will be started (if
present on the system). If the active file is under the *bin* directory, it
will be run as a script.


#### Default Build Tasks

File Type | Primary (<kbd>F7</kbd>) | Secondary (<kbd>Ctrl</kbd>+<kbd>F7</kbd>)
------------ | -------------------- | -----------------------------------------
`pubspec.yaml` | `pub get` | Show multiple options.
`.dart` | `dart2js` | Run command line app.


---


### Regular Build System

You can manually change the current build system in the main menu:
**Tools → Build System**. If you select **Dart**, a few build tasks will
become available.

#### Using Build Tasks

The default build task will run `dartjs` on the active file. The default
build task is run with <kbd>Ctrl</kbd>+<kbd>B</kbd> (<kbd>⌘</kbd>+<kbd>B</kbd>).

You can browse other build tasks using the command palette and searching for
'Dart'.


### Related Key Bindings

Key Sequence | Function
------------ | --------------------------------------------------------------------
<kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>.</kbd>, <kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>.</kbd> | Shows *Build: Dart: \** commands in the command palette.