In this topic we'll learn the basics about Sublime Text settings so you can use settings effectively with the Dart package.

#### Dart Syntax-Specific Settings

These settings live in *Packages/User/Dart.sublime-settings* and will be applied **only** to files with a *.dart* extension.

 Edit this settings exclusively to modify behavior related to *.dart* files (like white space handling, etc.). To open this file quickly, bring up the command palette (<kbd>Ctrl+⇧+P</kbd>) and then select **Preferences: Dart Settings - File Type (User)**. Alternatively, you can use the **Preferences** menu.

#### Global Settings

These settings live in *Packages/User/Dart - Plugin Settings.sublime-settings* and are seen by all views in Sublime Text, regardless of their file type. Edit this file to change this package's settings.

To quickly open your user global settings, bring up the command palette (<kbd>Ctrl+⇧+P</kbd>) and then select **Preferences: Dart Settings - User**.

As a counterpart to the User global settings file just mentioned, there's a Default global settings file (command palette,  then **Preferences: Dart Settings - Default**). You should **never edit this file**—it can be overwritten without notice. Use this file merely to check what settings are available and their default values.
