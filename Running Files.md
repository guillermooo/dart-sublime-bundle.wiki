You can run Dart files
without leaving Sublime Text.

The Dart plugin for Sublime Text requires
that you follow the [pub package layout][pub] conventions.


### Smart Run

Detects the current file type
and automatically starts the most suitable action. 

To take full advantage of Smart Run,
you need to configure the following settings:

- `dart_dartium_path`
- `dart_user_browsers`

See the [Settings](Settings) section
for more information.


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

[pub]: https://www.dartlang.org/tools/pub/package-layout.html
