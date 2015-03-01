At the time of this writing,
we're using Package Control
to distribute this plugin
to users.

Some remarks:

This plugin is released
from a [separate repository][releases].

To make a new release,
run the following commands
from a PowerShell console:

	py -3 scripts/make_release.py
	# edit changelog and Package Control message for the new version
	bin/Publish -Tag <tag_name>

All build scripts are being rewritten in Dart.
At the moment, though,
both Python and Dart scripts are used.

In order for a version to reach users,
it must be tagged.
PC is strict about tagging
and uses the [semantic versioning][semver] scheme.

Currently, we're deploying the package 
as a folder under Sublime Text's
*Packages* folder.

If needed, the PC deployment configuration for this package
must be changed in the PC channel repository,
hosted on GitHub.
Instructions about all available options
can be found in the Package Control site.

[semver]: http://semver.org/
[releases]: https://github.com/guillermooo/dart-sublime-bundle-releases.
