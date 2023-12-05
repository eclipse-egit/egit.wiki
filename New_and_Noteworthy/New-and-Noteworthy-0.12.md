# Features

## Cherry-pick Conflict Handling Support

Cherry-pick now properly supports conflict handling. Conflicts can be
resolved using conflict markers in the file (displayed below) or using
the EGit Merge Tool. The original commit message is also preserved,
including a listing of files that had conflicts.

![Image:CherryPick3.png](New_and_Noteworthy/images/CherryPick3.png "Image:CherryPick3.png")

## Gerrit Configuration from Clone Wizard

A new wizard page simplifies push configuration for code review and
automatically configures adding a Gerrit `Change-Id:` footer to commits
if you are cloning a repository from Gerrit Code Review.

![Image:Egit-0.9-clone-wizard-gerrit-page.png](New_and_Noteworthy/images/Egit-0.9-clone-wizard-gerrit-page.png "Image:Egit-0.9-clone-wizard-gerrit-page.png")

## Preference for inserting Signed-off-by automatically

There is a new preference to automatically add your `Signed-off-by:`
footer to all your commits.

## Repository Configuration in Preferences

You may now edit the repository configuration from a new preference
page.

![Image:Egit-0.12-RepositoryConfiguration.png](New_and_Noteworthy/images/Egit-0.12-RepositoryConfiguration.png "Image:Egit-0.12-RepositoryConfiguration.png")

## Configurable Date Format and Change Set Labels in Synchronize View

In the Synchronize View date format and change set labels are now
configurable.

## New Toolbar and Menu Actions

-   "Expand All" Button has been added to Synchronize View Tool Bar
-   "Commit..." action has been added to context menu in Repositories
    View
-   A new "Switch to ..." sub-menu simplifies checking out branches from
    the team menu

![Image:Egit-0.12-SwitchToSubmenu.png](New_and_Noteworthy/images/Egit-0.12-SwitchToSubmenu.png "Image:Egit-0.12-SwitchToSubmenu.png")

## Enhancements "Compare With"

-   "Compare With \> HEAD Revision" is now available for folders and
    projects
-   Compare with symbolic Refs (e.g. FETCH_HEAD) has been added

![Image:Egit-0.12-CompareWithRef.png](New_and_Noteworthy/images/Egit-0.12-CompareWithRef.png "Image:Egit-0.12-CompareWithRef.png")

## Simplify Fetch and Push Wizard

The simplified fetch and push wizard pages are now also used for remote
configuration in the Repositories View.

![Image:Egit-0.12-SimplifiedFetchConfiguration.png](New_and_Noteworthy/images/Egit-0.12-SimplifiedFetchConfiguration.png "Image:Egit-0.12-SimplifiedFetchConfiguration.png")

## Pull for Multiple Repositories

You may now run the pull action simultaneously for multiple selected
repositories, either from the Git Repositories View or by selecting the
projects in the Project Explorer.

![Image:Egit-0.12-MultiRepoPull.png](New_and_Noteworthy/images/Egit-0.12-MultiRepoPull.png "Image:Egit-0.12-MultiRepoPull.png")

# Performance Improvements

Performance of History View was enhanced

# Bugs Closed

[87 bugs and 21 enhancement
requests](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2011-05-01;chfield=bug_status;query_format=advanced;order=Importance;chfieldfrom=2011-02-24;bug_status=RESOLVED;bug_status=CLOSED;resolution=FIXED;resolution=DUPLICATE;product=EGit;classification=Technology)
were closed.

# Commits

[EGit 0.12 - commits in gitweb](http://egit.eclipse.org/w/?p=egit.git;a=shortlog;h=stable-0.12;hp=v0.11.3;opt=--no-merges)
