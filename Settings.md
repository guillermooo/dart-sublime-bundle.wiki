These are the most interesting settings for users. Other settings can be
consulted in *Support/Preferences.sublime-settings*.


### `dart_sdk_path`

Path to the SDK directory.


### `dart_dartium_path`

Path to the directory containing Dartium. In OSX, it's the directory
containing Chromium.app.

    "dart_dartium_path": "C:\\Dart\chromium"


### `dart_user_browsers`

Maps arbitrary names to full paths to executables. The reserved 'default' name
points to the default user browser. It must be a key in the dictionary.

    "dart_user_browsers": {
        "internet explorer": ""C:\\Program Files\\Internet Explorer\\iexplore.exe"",
        "chrome": "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe",
        "default": "chrome"
    },