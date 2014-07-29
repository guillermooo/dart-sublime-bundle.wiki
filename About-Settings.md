Mastering settings in Sublime Text can be a bit daunting at first.

These are only the basics so you can use settings with the Dart package for Sublime Text.

#### Dart-specific Settings

These live in files named *Dart.sublime-settings*. This settings will **only** be seen by *.dart* files. That means that the active file in Sublime Text must be a *.dart* file in order for these settings to be applied to it.

You should only ever edit the *Packages/User/Dart.sublime-settings* file to modify Dart-specific settings. To open this file quickly, open the command palette (<kbd>Ctrl+Shift+P</kbd>), then select **Preferences: Dart Settings - User**. Open the *Default* file only for reference, to see which options are available and their default values.

#### Global Settings

Global settings are seen by all views in Sublime Text. They are located mainly in *Packages/User/Preferences.sublime-settings*. These settings are applied to all views, regardless of their file type.

Why are they useful?

Imagine you want to see output from the Dart package logger. If you only change the setting in your *Dart.sublime-settings* file, the logger will see that value only when a *.dart* file is active.

Therefore, in the case of the logger, it makes more sense to edit *User/Preferences.sublime-settings*. This way, the logger will use your chosen value even when you're editing *.py* files, or any type of file.

And **here's the confusing part**: If you have different values in *User/Dart.sublime-settings* and *User/Preferences.sublime-settings*, the value seen by the logger will change depending on which type of file is the active one.

(The logger actually doesn't refresh its settings at present, so it will grab whatever value is the current one for the first active view after start-up, and use that forever, regardless of your other settings. Extra confusion! This will be fixed in the future.) 