# EGit

## New Preference

EGit 5.9 has a new preference for the "Commit and Push" button in the
Git Staging view:

![](New_and_Noteworthy/images/EGit_5.9_Commit_And_Push_Preference.png "EGit_5.9_Commit_And_Push_Preference.png")

With the new preference, users can make that button always show a push
confirmation dialog, where the push target (upstream repository, or
branch to push to) can be changed. If the preference is <em>not</em>
checked, EGit will push directly to the upstream branch configured for
the currently checked-out branch and will show the dialog only if there
is no upstream branch configured.

When there are no staged changes, the button reads "Push HEAD..." and
will always show a dialog.

## Other Changes

EGit 5.9 includes some less noticeable improvements in the UI, plus a
number of bug fixes. The complete list of new features and bug fixes is
available in the
[release notes](https://projects.eclipse.org/projects/technology.egit/releases/5.9.0/).

# Contributors

The following 4 developers worked on this release:

Gunnar Wagenknecht, Matthias Sohn, Michael Keppler, Thomas Wolf

# See Also

See also the [new features in
JGit](JGit/New_and_Noteworthy/5.9 "wikilink") for additional
information.
