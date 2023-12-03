# Features

- "Fetch from Gerrit..." recognizes Gerrit fetch command copied to
    clipboard (https://git.eclipse.org/r/#/c/9391)
- Linked resources are now handled correctly
    (https://git.eclipse.org/r/#/c/3680/). They are typically ignored
    unless they point to a resource within the same repository as the
    containing project. In that case they are decorated according to
    their git status, and one can operate on them along with regular
    resources.
- Added git clean action for repositories
- Repositories View: added "Show In" support for resources and tags
- Repositories View: Add "History" to Show In menu for all
    perspectives
- History View: filtered files are now highlighted in file diff viewer
- Commit Dialog: Changed table to filtered tree in order to enable
    quick filtering of file list
- New preference (on by default): Automatically ignore derived
    resources by adding them to .gitignore
- Improved support for logical models in "Compare With" operation
- Perform synchronization for logical models in Commit and History
    View
- Support fast-forward mode configuration in EGit's merge
    - Global config: `merge.ff` with values `true`, `false` or `only`
    - For specific branches: `branch.`<name>`.mergeoptions` with
        values `--ff`, `--no-ff` or `--ff-only`
- Merge Tool can now also be used for conflicts of applying stashed
    changes
- Font and colors of headlines in diff tab of commit viewer can now be
    customized via preferences
- Added checkbox for nested project search to "Import Projects" page

# API changes

- [RepositoryFinder](https://git.eclipse.org/r/#/c/3680/25/org.eclipse.egit.core/src/org/eclipse/egit/core/project/RepositoryFinder.java)
    has now a more concise API for handling linked resources when
    searching candidate repositories for a project. **The default search
    behavior has changed: linked resources are now ignored during the
    search instead of being traversed**. Any code that depends on the
    old default behavior should now use the new find method that also
    takes a boolean in order to control the traversing of linked
    resources.

# Performance Improvements

- Only refresh projects with changed resources
- Synchronize View: Fixed performance problem with
    GitModelCache#getChildren
- Synchronize View: Only refresh on repository change if affected

# Bug Fixes

[54 Bugs and 4 enhancement requests](https://bugs.eclipse.org/bugs/buglist.cgi?list_id=3805932&resolution=FIXED&resolution=DUPLICATE&classification=Technology&chfieldto=2013-02-22&chfield=resolution&query_format=advanced&chfieldfrom=2012-12-20&bug_status=RESOLVED&bug_status=VERIFIED&bug_status=CLOSED&product=EGit)
were closed

# Contributors

The following 14 developers worked on this release:

Dani Megert, Dariusz Luksza, Francois Rey, Gunnar Wagenknecht, Laurent
Goubet, Markus Duft, Markus Keller, Matthias Sohn, Robin Rosenberg,
Robin Stocker, Snjezana Peco, Stefan Lay, Tobias Pfeifer, Tomasz Zarna
