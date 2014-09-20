## Getting Started

### Handy Sublime Text Shortcuts

Operating System   | Action | Keyboard Shortcut
------------------ | ------------- | ------
Linux   | Open Command Palette | <kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>P</kbd>
OS X    | Open Command Palette | <kbd>⌘</kbd>+<kbd>⇧</kbd>+<kbd>P</kbd> 
Windows | Open Command Palette | <kbd>Ctrl</kbd>+<kbd>⇧</kbd>+<kbd>P</kbd>

---

To take full advantage of this package,
follow these steps:

1. [Install the Dart SDK][sdk]
2. In Sublime Text,
   open your Dart settings file
   (see further below for instructions)
3. Set `dart_sdk_path` to the path
   where the Dart SDK is located on your system

```json
{
	"dart_sdk_path": "/path/to/dart-sdk"
}
```

**Note:** This is **not** the path to the *bin* directory
within the Dart SDK,
but the SDK's top-level directory.

---

To open your user Dart settings file conveniently
(*Packages/User/Dart - Plugin Settings.sublime-settings*),
you can use the menus or the command palette:

**Using Menus**

Go to **Preferences → Package Settings → Dart → Settings – User**.

**Using the Command Palette**

Open the command palette (see top),
then select **Preferences: Dart Settings - User**.


## Dart Package Installation

You can install this package
in two ways.


### Using Package Control

Installing through [Package Control][1]
is the recommended way:

- Open the command palette (see top)
- Type 'install'
- Select **Package Control: Install Package**
- Type 'dart'
- Select **Dart**

You may need to restart Sublime Text
before you can start using all the features
in the Dart package.


### Manually

- Clone this repository
- Copy its content to a new *Dart* directory
  inside Sublime Text's *Packages* folder

To quickly find your *Packages* folder,
select **Preferences → Browse Packages**
from the Sublime Text menu
or use the command palette (**Browse Packages** item).

---

Looking for an IDE experience? Try [Dart Editor][2], the
[Dart plugin for Eclipse][3], or the [Dart plugin for IntelliJ/WebStorm][4].


[1]: http://wbond.net/sublime_packages/package_control
[2]: http://www.dartlang.org/editor
[3]: http://news.dartlang.org/2012/08/dart-plugin-for-eclipse-is-ready-for.html
[4]: http://plugins.intellij.net/plugin/?id=6351
[sdk]: http://www.dartlang.org/tools/sdk/