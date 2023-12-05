# Pull Support

EGit now supports
[Pull](EGit/User_Guide#Pulling_New_Changes_from_Upstream_Repositories "wikilink")
for branches which are configured to track remote branches. When local
branches are created based on a remote tracking branch EGit will
automatically establish a tracking relationship.

# Rebase Support

EGit now supports [Rebase](User-Guide#Rebasing "wikilink") with
options to abort, skip, and continue when rebase finds conflicts .

![Image:EGit-0.10-StartRebaseFromRepoView.png](New_and_Noteworthy/images/EGit-0.10-StartRebaseFromRepoView.png "Image:EGit-0.10-StartRebaseFromRepoView.png")

When conflicts are detected during rebase the following dialog presents
the options how to proceed

![Image:EGit-0.10-RebaseConflictDialog.png](New_and_Noteworthy/images/EGit-0.10-RebaseConflictDialog.png "Image:EGit-0.10-RebaseConflictDialog.png")

# Cherry-pick Support

EGit now supports
[Cherry-pick](User-Guide#Cherry_Picking "wikilink")

![Image:CherryPick1.png](CherryPick1.png "Image:CherryPick1.png")

# Merge Tool

EGit now supports a [visual merge
tool](EGit/User_Guide#Using_Merge_Tool "wikilink") to better support
resolving conflicts detected during merge, rebase or cherry-pick

![Image:Egit-0.10-merge-tool.png](New_and_Noteworthy/images/Egit-0.10-merge-tool.png "Image:Egit-0.10-merge-tool.png")

# Synchronize View - Local Changes in Changeset Mode

EGit now shows current working tree and index status in changeset mode.

![Image:EGit-0.10-working-tree-and-staged-changes-in-changeset.png](New_and_Noteworthy/images/EGit-0.10-working-tree-and-staged-changes-in-changeset.png "Image:EGit-0.10-working-tree-and-staged-changes-in-changeset.png")

Those two nodes will only appear when "Include local uncommited changes
in comparison" option was selected in synchronization dialog and when
there are any staged or locally made changes.

# HTTP Authentication

EGit now supports HTTP basic and digest authentication. This helps users
sitting behind firewalls which often block `git:` and `ssh:` traffic.
User credentials can be optionally stored in the Eclipse Secure Store.

# Repositories View Improvements

## Drag and Drop Support

The repositories view now supports drag and drop. You can drag a folder
or a list of folders from the file system into the Repositories View. If
the folders are a valid Git repository or a direct parent of a .git
folder, they will be added as a repository to the view.

## Support for References

The Repositories View now displays References like HEAD, FETCH_HEAD and
provides corresponding checkout and create branch menu actions.
![Image:Egit-0.10-repoview-refsupport.png](New_and_Noteworthy/images/Egit-0.10-repoview-refsupport.png "Image:Egit-0.10-repoview-refsupport.png")

# History View Enhancements

The History View coding has been cleaned up, this yields some
performance improvements.
Also some menu actions have been added on the commit list's context
menu.

![Image:Egit-0.10-history-commitmenu.png](New_and_Noteworthy/images/Egit-0.10-history-commitmenu.png "Image:Egit-0.10-history-commitmenu.png")

# Auto-wrapping Commit Messages

The EGit commit dialog can now auto-wrap the commit message.

# PDE Build Fetch Factory

In the **org.eclipse.egit.fetchfactory** plug-in TODO

# Bugs Closed

[74 EGit Bugs](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2010-12-15;query_format=advanced;chfield=bug_status;chfieldfrom=2010-09-23;bug_status=RESOLVED;bug_status=CLOSED;resolution=FIXED;classification=Technology;product=EGit)
have been closed since 0.9

# Commits

[EGit 0.10 - commits in gitweb](http://egit.eclipse.org/w/?p=egit.git;a=shortlog;h=stable-0.10;hp=v0.9.3;opt=--no-merges)
