# Editing Dart Sublime Language File

If you are interested in editing the language syntax file for this project you will need to first generate the YAML file to edit on, and then convert the YAML file back to `Dart.tmLanguage`.

### Generating `Dart.YAML-tmLanguage` **from** `Dart.tmLanguage`
1. Clone this repo on your local machine
2. Make sure you have the [AAAPackageDev](https://github.com/SublimeText/AAAPackageDev) package installed on Sublime Text
3. Open `Dart.tmLanguage` in Sublime
4. Open the command palette and select the command `z:AAAPackageDev: Convert to YAML and Rearrange Syntax Definition`

### Converting `Dart.YAML-tmLanguage` **to** `Dart.tmLanguage`
1. Refer to steps 1 and 2 in the previous section
2. Open `Dart-YAML-tmLanguage` in Sublime
3. Open the command palette and select the command `z:AAAPackageDev: Convert (YAML, JSON, PList) to...`