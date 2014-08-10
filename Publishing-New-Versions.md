At the time of this writing, we're using Package Control to distribute this
package to users. Some remarks:

In order for a version to reach users, it must be tagged. PC is strict about
tagging; it uses the semantic versioning scheme.

Currently, we're deploying the package as a folder under Sublime Text's
*Packages* folder.

If needed, the PC deployment configuration for this package must be changed in
the PC channel repository, hosted on GitHub. Instructions about all
available options can be found in the Package Control site.

---

**Note:** Scripts included in this package will build *.sublime-package* files
for you and deploy them locally so it's easier to test them. Keep in mind that
the end-user might be seeing different results because PC uses a folder instead.

(The dev scripts in this package should be changed to use the same deployment
type as our PC configuration.)
