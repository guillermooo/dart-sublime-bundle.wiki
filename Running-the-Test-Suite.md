### Running Tests in the CI Server

This repository is connected to a Travis CI server. Every pull request and commit triggers a run of the test suite. You don't need to do anything in this case.

### Running Tests Locally

While working on this package locally, it may be helpful to run the tests now and then. To do so, follow these steps:

#### Activating the Development Build Systems

First, make sure **Tools → Build Systems → Run** is selected in the main menu.

This will activate the development build systems specified in the *Dart.sublime-project*. These build systems are different to the ones included in *Support/Dart.build-system*. The second ones are meant for end-users, that is, developers working on dart code.

#### Running All Tests

Using the command palette (<kbd>Ctrl+Shift+P</kbd>), select **Build: Dart - Test (All)**.

#### Running the Tests in the Current File

- Activate the corresponding file in Sublime Text.
- Using the command palette, select **Build: Dart - Test (This File Only)**.