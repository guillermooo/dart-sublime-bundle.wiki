Mastering settings in Sublime Text can be a bit daunting at first.

These are only the basics so you can use settings with the Dart package for Sublime Text.

#### Dart-specific Settings

These live in files named *Dart.sublime-settings*. This settings will **only** be seen by *.dart* files. That means that the active file in Sublime Text must be a *.dart* file in order for these settings to be applied to it.

You should only ever edit the *Packages/User/Dart.sublime-settings* file to modify behavior related to *.dart* files (like white space handling, etc.). To open this file quickly, open the command palette (<kbd>Ctrl+Shift+P</kbd>), then select **Preferences: Dart Settings - User**.

#### Global Settings

Global settings are seen by all views in Sublime Text. They are located in *Packages/User/Preferences.sublime-settings*. These settings are applied to all views, regardless of their file type.

Most of the settings you will want to edit to control different aspects of this packages will be found among the global settings.
