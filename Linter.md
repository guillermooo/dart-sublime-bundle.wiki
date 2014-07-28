## Using the Linter

### Getting Started

The code linter is deactivated by default. To activate this feature you must
set the `dartlint_active` setting to `true`.

Always edit your Dart settings in *Packages/User/Dart.sublime-settings*.

To open this file, you can use the command palette (<kbd>Ctrl+Shift+P</kbd>), then
select **Preferences: Dart Settings – User**.

##### Example:

```json
{
  "dartlint_active" : true
}
```

### Configuration

The linter will run when Dart scripts are loaded or saved. You can change this
behavior through the `dartlint_on_load` and `dartlint_on_save` settings.


### Customizing Highlight Colors

Use the following settings:

- `dartlint_underline_color_error`
- `dartlint_underline_color_warning`
- `dartlint_underline_color_info`

To customize gutter icons:

`dartlint_gutter_icon_error`
`dartlint_gutter_icon_warning`
`dartlint_gutter_icon_info`

Paths to icons must start at the *Packages* directory.

##### Example:

```json
{
  "dartlint_gutter_icon_error" : "Packages/Users/Icons/error.png"
}
```

### Linter Popup Configuration

Use `dartlint_show_popup_level` setting to control when the pop up should
show. Valid values are:

- `ERROR`
- `WARNING`
- `INFO`
