Basic Dart support for Sublime Text 3. These are the current features at a
glance:

* Syntax highlighting
* Comment/uncomment lines and text blocks
* Snippets
* JavaScript translation through `dart2js` using ST3's build system
* Pub support to manage Dart packages
* Code linting using `dartanalyzer`
* Basic symbol navigation using ST3's built-in symbol indexing

Most features are only active in files with a `.dart` extension.

Check out or [introductory video][6] for a short tutorial on using this package.


## Getting Started

Follow these steps to take full advantage of this package.

1. [Download and install the Dart SDK][sdk]
2. Make sure the SDK's `bin` directory is on your PATH
3. Set the `dartsdk_path` variable in your ST3 user settings


[1]: http://wbond.net/sublime_packages/package_control
[2]: http://www.dartlang.org/editor
[3]: http://news.dartlang.org/2012/08/dart-plugin-for-eclipse-is-ready-for.html
[4]: http://plugins.intellij.net/plugin/?id=6351
[5]: http://github.com/dart-lang/dart-textmate-bundle
[6]: http://news.dartlang.org/2013/02/using-dart-with-sublime-text.html
[sdk]: http://www.dartlang.org/tools/sdk/