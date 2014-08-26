Mastering settings in Sublime Text can be a bit daunting at first.

In this topic we'll explain the basics so you can use settings effectively with the Dart package.

#### Dart-specific Settings

These live in *Packages/User/Dart.sublime-settings*. Settings defined in this file will be seen **only** by files with a *.dart* extension. Put differently—the active file in Sublime Text must be a *.dart* file in order for these settings to apply.

You should only ever edit the *Packages/User/Dart.sublime-settings* file to modify behavior related to *.dart* files (like white space handling, etc.). To open this file quickly, open the command palette (<kbd>Ctrl+Shift+P</kbd>) and then select **Preferences: Dart Settings - Dart File Type**.

#### Global Settings

Global settings are seen by all views in Sublime Text. They are located in *Packages/User/Preferences.sublime-settings*. Settings in this file apply to all views, regardless of their file type. Most of the settings you will want to edit to control different aspects of this packages will be found in this file.

To quickly open your user global settings, open the command palette (<kbd>Ctrl+Shift+P</kbd>) and then select **Preferences: Dart Settings - User**. (This is a Sublime Text built-in command.) You can edit this file freely.

To quickly open the Dart Package's default settings file, open the command palette (<kbd>Ctrl+Shift+P</kbd>) and then select **Preferences: Dart Settings - Default (Global)**. You can open this file to check the available options and their default values, but you should **never edit this file**—it will most likely be overwritten without notice.
