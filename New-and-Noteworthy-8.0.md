# EGit - 8.0

EGit 8.0.0 requires Java 25 and Eclipse 2026-09 (4.41) or newer.
(Changes: [1254616](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1254616), [1255200](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1255200))

## Git Repositories View

### Fetch and Push All Submodules
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

The `Submodules` node and the submodule nodes of the `Git Repositories` view have two new context menu entries:
`Fetch Submodules` and `Push Submodules`.
They fetch from or push to the configured remote of each submodule.
Submodules without a configured remote are skipped.

Issue: [#172](https://github.com/eclipse-egit/egit/issues/172),
change: [1236516](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1236516)

### Create Files and Folders in the Working Tree
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

The `Working Tree` node and its folders now have a `New > File...` and a `New > Folder...` context menu entry.
You can create files outside of any project without leaving the `Git Repositories` view.
Use `/` in the name to create intermediate folders.
A new file opens in an editor.

Change: [1250809](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1250809)

### Tidier Context Menu for Repositories
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

The context menu of a repository groups rarely used commands into two submenus:

- `Maintenance` contains `Clean...` and `Collect Garbage`.
- `Remove Repository` contains `From View` and `Delete from Disk...`.

The destructive removal commands now need one deliberate extra step.

Issue: [#198](https://github.com/eclipse-egit/egit/issues/198),
change: [1239860](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1239860)

---
## Submodules

### Update Submodules on Checkout
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

EGit can now update the submodules after a checkout, so that they match the checked-out branch.
For repositories with submodules, the checkout dialog and the checkout confirmation of the `Git Repositories` view show a new `Also update submodules` check box.
The same option is available as `Update submodules after checkout` in `Preferences > Version Control (Team) > Git > Projects`.
It is off by default.

A failed submodule update does not fail the checkout.
If untracked files in a submodule block the update, a dialog lists them and offers to overwrite them.
Nested submodules are not updated.

Change: [1248051](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1248051)

### Update Submodule in the Staging View
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

`Replace With` commands failed for submodule entries in the `Git Staging` view with an internal error.
They are no longer offered for submodules.
If the work tree of a submodule is not at the commit recorded in the parent repository, the `Git Staging` view offers `Update Submodule` instead.

Change: [1249731](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1249731)

---
## History View

### No More Limit on the Number of Commits
<details>
<summary>Contributors</summary>

- Federico Jeanne
</details>

The `History` view loads commits step by step while you scroll.
When you search, it loads the complete history, so the search finds all matching commits.
The `Maximum number of commits to show` preference and the "list is incomplete" warning are gone.

Issue: [#205](https://github.com/eclipse-egit/egit/issues/205),
changes: [1253891](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253891), [1253892](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253892)

---
## Fetch and Push

### Fetch and Push Results as Notifications
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

The results of fetch and push now show as non-blocking notifications by default, instead of modal dialogs.
The notification gives access to the full result dialog.
To get the dialogs back, use `Preferences > Version Control (Team) > Git > Confirmations and Warnings`.

Issue: [#207](https://github.com/eclipse-egit/egit/issues/207),
change: [1253380](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253380)

---
## Performance

### Faster Branch Switch in Large Workspaces
<details>
<summary>Contributors</summary>

- Federico Jeanne
- Robin Mennig
</details>

A branch switch in a workspace with many projects is much faster:

- The refresh of the workspace after a checkout is faster.
  In a workspace with about 2,000 projects it went down from about 14 to under 2 seconds.
- The `Git Staging` view updates much faster after a branch switch that touches many folders.
  Before, it could block the UI for minutes.
  It also skips rebuilds that a newer change has already made obsolete, for example during a rebase.
- EGit finds the projects that contain changed files faster.

Issues: [#215](https://github.com/eclipse-egit/egit/issues/215), [#219](https://github.com/eclipse-egit/egit/issues/219),
changes: [1253850](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253850), [1253851](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253851), [1251186](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1251186), [1251187](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1251187), [1254277](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1254277)

### Git Status Computation
<details>
<summary>Contributors</summary>

- Lars Vogel
- Federico Jeanne
</details>

- A running computation of the Git status is no longer cancelled and restarted when new changes arrive.
  It finishes and runs once more afterwards.
- At most two full status computations run at the same time across all repositories.
  They no longer block the shared worker threads of Eclipse.
- In workspaces with several repositories, workspace operations no longer wait while EGit loads the Git mapping of a project.

Issue: [#208](https://github.com/eclipse-egit/egit/issues/208),
changes: [1247087](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1247087), [1248951](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1248951), [1247086](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1247086)

### Faster Interactive Rebase View and Rename Tracking
<details>
<summary>Contributors</summary>

- Robin Mennig
- Florian Schwabe
</details>

- The `Git Interactive Rebase` view is faster when you select many commits, for example to skip them.
- The `History` view reads less data when it follows renames of a file.

Issue: [#209](https://github.com/eclipse-egit/egit/issues/209),
changes: [1248967](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1248967), [1248955](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1248955)

---
## Bug Fixes

### Merge Tool Shows Each Conflict During a Rebase
<details>
<summary>Contributors</summary>

- Robin Mennig
</details>

If a rebase stops more than once with a conflict in the same file, the merge tool now shows the current conflict.
Before, it kept the content of the first conflict.

Issue: [#217](https://github.com/eclipse-egit/egit/issues/217),
change: [1252331](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1252331)

### Other Fixes
<details>
<summary>Contributors</summary>

- Lars Vogel
</details>

- Creating a branch while a `Commit Viewer` is open no longer fails with "Invalid thread access".
  ([1262523](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1262523))
- The warning in the `Git Staging` view no longer covers the commit message after a resize.
  ([1253289](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1253289))
- Git decorations no longer force the font of views onto trees in dialogs, such as the working set wizard.
  ([eclipse.platform#1326](https://github.com/eclipse-platform/eclipse.platform/issues/1326), [1252588](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1252588))
- The `git_config` template variable works again with newer JDT UI versions.
  ([1251154](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1251154))
- `Update Submodule` waits for a discard or stash of uncommitted changes to finish, and reports errors with a clear message.
  ([1246104](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1246104))
- Deleting a project no longer logs "Git team provider configuration has gone missing".
  ([1249926](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1249926))
- `Open All Projects` skips closed projects whose `.project` file is missing and logs one warning instead of one error per project.
  ([1248130](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/1248130))

---
## Other Changes

Find the complete list of changes in the [Release Notes](https://projects.eclipse.org/projects/technology.egit/releases/8.0.0).

# Contributors

The following developers authored changes in this release (listed alphabetically):

- Federico Jeanne
- Robin Mennig,
- Florian Schwabe,
- Matthias Sohn,
- Lars Vogel,
- Thomas Wolf
