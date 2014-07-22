## Getting Started

Follow these steps to take full advantage of this package.

1. [Download and install the Dart SDK][sdk]
2. Make sure the SDK's `bin` directory is on your PATH
3. Set `dartsdk_path` in your ST3 user settings (**command palette → Preferences: Dart Settings – User**)

##### Example:

```json
    {
      "dartsdk_path" : "/Users/foo/dart-sdk"
    }
```


## Dart Package Installation

You can install the Dart package in two ways.

### Using Package Control

Installing through the [Package Control][1] plugin is the recommended way:

- Open the command palette (<kbd>Ctrl+Shift+P</kbd> or <kbd>⌘+Shift+P</kbd>)
- Type 'install'
- Select **Package Control: Install Package**
- Type 'Dart'
- Select 'Dart'

You may need to restart ST3 before you can start using all the features in the
package.

### Manually

- Clone this repository
- Copy its content to a new *Dart* directory inside *Packages*

To quickly open your *Packages* folder, select **Preferences → Browse Packages**
from the ST3 menu or use the command palette.

---

Looking for an IDE experience? Try [Dart Editor][2], the
[Dart plugin for Eclipse][3], or the [Dart plugin for IntelliJ/WebStorm][4].


[1]: http://wbond.net/sublime_packages/package_control
[2]: http://www.dartlang.org/editor
[3]: http://news.dartlang.org/2012/08/dart-plugin-for-eclipse-is-ready-for.html
[4]: http://plugins.intellij.net/plugin/?id=6351
[5]: http://github.com/dart-lang/dart-textmate-bundle
[6]: http://news.dartlang.org/2013/02/using-dart-with-sublime-text.html
[sdk]: http://www.dartlang.org/tools/sdk/