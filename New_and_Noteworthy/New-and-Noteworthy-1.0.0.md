# Features

## Git Commit Search and Commit Viewer

- **Search \> Search... \> Git Search** opens the new Git commit
    search wizard

![Image:Egit-1.0-commit-search.png](New_and_Noteworthy/images/Egit-1.0-commit-search.png "Image:Egit-1.0-commit-search.png")

- Double clicking a commit in the search result opens the new Commit
    Viewer

![Image:Egit-1.0-commit-search-result.png](New_and_Noteworthy/images/Egit-1.0-commit-search-result.png "Image:Egit-1.0-commit-search-result.png")

## Staging View

- The new Staging View shows the "git status" for the selected
    repository.
- Drag and drop files you want to stage and use commit to commit the
    staged changes.
- Double clicking a file opens a Compare View showing the diff which
    isn't yet staged / is staged already.

![Image:Egit-1.0-staging-view.png](New_and_Noteworthy/images/Egit-1.0-staging-view.png "Image:Egit-1.0-staging-view.png")

## Blame Annotations

EGit now supports displaying *blame* annotations in the editor showing
commit and author information for each line in a file.

![Image:Egit-1.0-blame-ruler.png](New_and_Noteworthy/images/Egit-1.0-blame-ruler.png "Image:Egit-1.0-blame-ruler.png")

## New Menu Actions

- Compare index with HEAD
- Replace with HEAD, commit and ref
- commit action in Synchronize View

## Usability improvements

### History View

- improved graph rendering
- support for relative dates

![Image:Egit-1.0-improved-history-view.png](New_and_Noteworthy/images/Egit-1.0-improved-history-view.png "Image:Egit-1.0-improved-history-view.png")

### Synchronize View

- improved menus and synchronize wizard

![Image:Egit-1.0-dynamic-synch-menu.png](New_and_Noteworthy/images/Egit-1.0-dynamic-synch-menu.png "Image:Egit-1.0-dynamic-synch-menu.png")

- auto-fetching changes before synchronize

![Image:Egit-1.0-synch-auto-fetch.png](New_and_Noteworthy/images/Egit-1.0-synch-auto-fetch.png "Image:Egit-1.0-synch-auto-fetch.png")

### Commit

- enhanced commit dialog

![Image:Egit-1.0-commit-dialog.png](New_and_Noteworthy/images/Egit-1.0-commit-dialog.png "Image:Egit-1.0-commit-dialog.png")

- commit viewer with notes support

![Image:Egit-1.0-commit-note-viewer.png](New_and_Noteworthy/images/Egit-1.0-commit-note-viewer.png "Image:Egit-1.0-commit-note-viewer.png")

- non-modal commit from staging view

### Improved Share Project Wizard

- The improved Share Project Wizard allows to relocate a new project
    which has been created in the Eclipse workspace under an already
    existing or newly created git repository.

![Image:Egit-1.0-share-project-wizard.png](New_and_Noteworthy/images/Egit-1.0-share-project-wizard.png "Image:Egit-1.0-share-project-wizard.png")

## Git Repositories view

### Branch commits

The latest commit on branches and tags can now be displayed in the Git
Repositories view by selecting the changeset icon on the toolbar.

![Image:Egit-1.0-branch-commits.png](New_and_Noteworthy/images/Egit-1.0-branch-commits.png "Image:Egit-1.0-branch-commits.png")

## GitHub Connector

### Issues

GitHub issues can be added as a Mylyn Task repository and can appear
under queries in the Task List view.

![Image:GitHubMylynIssueQueryPage.png](New_and_Noteworthy/images/GitHubMylynIssueQueryPage.png "Image:GitHubMylynIssueQueryPage.png")

Issues can be created, edited, and commented on using the task editor.

![Image:GitHubMylynIssueEditor.png](New_and_Noteworthy/images/GitHubMylynIssueEditor.png "Image:GitHubMylynIssueEditor.png")

### Gists

GitHub [gists](http://gist.github.com) can be added as a Mylyn Task
Repository and can appear under queries in the Task List view. Gists can
be edited and commented on using the task editor.

![Image:GitHubMylynGistEditor.png](New_and_Noteworthy/images/GitHubMylynGistEditor.png "Image:GitHubMylynGistEditor.png")

Gists can also be created from the GitHub menu when selecting files or
from text selections in the editors.

# Bugs Closed

[28 bugs and 12 enhancement
requests](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2011-05-26;chfield=bug_status;query_format=advanced;order=Importance;chfieldfrom=2011-05-02;bug_status=RESOLVED;bug_status=CLOSED;resolution=FIXED;resolution=DUPLICATE;product=EGit;classification=Technology)
were closed.

# Commits

[EGit 1.0 - commits in gitweb](http://egit.eclipse.org/w/?p=egit.git;a=shortlog;h=stable-1.0;hp=v0.12.1;opt=--no-merges)
