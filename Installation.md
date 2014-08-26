## Getting Started

To take full advantage of this package, follow these steps:

1. [Install the Dart SDK][sdk]
2. In Sublime Text, open your user preferences (see below)
3. Set `dart_sdk_path` to the path where the Dart SDK is located on your system

```json
{
	"dart_sdk_path": "/path/to/dart-sdk"
}
```

**Note:** This is **not** the path to the `bin/` directory within the Dart SDK, but the SDK's top-level directory.

---

To open your user preferences (*Packages/User/Preferences.sublime-settings*), you can use the menus or the command palette:

**Using menus**

Preferences → Settings – User

**Using the command palette **

Open the command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>). Then select
**Preference: Settings - User**.


## Dart Package Installation

You can install this Dart package in two ways.


### Using Package Control

Installing through [Package Control][1] is the recommended way:

- Open the command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> or <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>)
- Type 'install'
- Select **Package Control: Install Package**
- Type 'Dart'
- Select 'Dart'

You may need to restart ST3 before you can start using all the features in the
Dart package.


### Manually

- Clone this repository
- Copy its content to a new *Dart* directory inside Sublime Text's *Packages* folder

To quickly find your *Packages* folder, select **Preferences → Browse Packages**
from the ST3 menu or use the command palette ('Browse Packages').

---

Looking for an IDE experience? Try [Dart Editor][2], the
[Dart plugin for Eclipse][3], or the [Dart plugin for IntelliJ/WebStorm][4].


[1]: http://wbond.net/sublime_packages/package_control
[2]: http://www.dartlang.org/editor
[3]: http://news.dartlang.org/2012/08/dart-plugin-for-eclipse-is-ready-for.html
[4]: http://plugins.intellij.net/plugin/?id=6351
[sdk]: http://www.dartlang.org/tools/sdk/