# Feature

## Fetch Change from Gerrit

![Image:Egit-0.11-fetchChangeFromGerritDialog.png](New_and_Noteworthy/images/Egit-0.11-fetchChangeFromGerritDialog.png "Image:Egit-0.11-fetchChangeFromGerritDialog.png")

A new wizard provides convenient fetching of changes from Gerrit

## Actions for Push and Fetch using upstream configuration

A couple of new actions (**Team \> Push to Upstream** and **Team \>
Fetch from Upstream**) allows to directly push to and fetch from the
remote stored in the upstream configuration of the currently checked out
branch without the need to go through a wizard each time.

![Image:Egit-0.11-project-menu.png](New_and_Noteworthy/images/Egit-0.11-project-menu.png "Image:Egit-0.11-project-menu.png")

## Simplified Wizards for Configuration of Fetch and Push

Simplified Fetch and Push Wizards were implemented which also behave
much closer to fetch and push in c git.

![Image:Egit-0.11-ConfigureFetchFromUpstream.png](New_and_Noteworthy/images/Egit-0.11-ConfigureFetchFromUpstream.png "Image:Egit-0.11-ConfigureFetchFromUpstream.png")

![Image:Egit-0.11-ConfigurePushToUpstream.png](New_and_Noteworthy/images/Egit-0.11-ConfigurePushToUpstream.png "Image:Egit-0.11-ConfigurePushToUpstream.png")

## History View

![Image:Egit-0.11-history-actions.png](New_and_Noteworthy/images/Egit-0.11-history-actions.png "Image:Egit-0.11-history-actions.png")

- Merge and Rebase can now be triggered from the History View
- A Revert action was implemented in the History View
- The commit message pane in the history view now shows links to
    navigate to next Tags / Branches reachable from the selected commit
- **Open Corresponding Task'' and**Add to Task Context''' actions
    provide integration with Mylyn's task handling

## Compare

- Comparison of trees was added so that **Compare with...** actions
    now also work on folders and projects.

![Image:Egit-0.11-GitTreeCompareView.png](New_and_Noteworthy/images/Egit-0.11-GitTreeCompareView.png "Image:Egit-0.11-GitTreeCompareView.png")

- **Compare with Commit...** was added
- **Compare with Branch or Tag...** was added

![Image:Egit-0.11-CompareWithMenu.png](New_and_Noteworthy/images/Egit-0.11-CompareWithMenu.png "Image:Egit-0.11-CompareWithMenu.png")

## EGit Mylyn Integration: Commit Dialog

The commit dialog is now integrated with Mylyn to populate it with
active task information.

![Image:Egit-mylyn.png](New_and_Noteworthy/images/Egit-mylyn.png "Image:Egit-mylyn.png")

## EGit Mylyn Integration: History View

The history view is integrated with Mylyn via the **Add to Task
Context** or **Open Corresponding Task** actions

![Image:Egit-mylyn-historyview.png](New_and_Noteworthy/images/Egit-mylyn-historyview.png "Image:Egit-mylyn-historyview.png")

## Performance Improvements

The following operations are now much faster:

- synchronize
- decoration of Eclipse resources
- opening commit dialog

# Bugs Closed

[43 bugs and 11 enhancement requests](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2011-02-10;query_format=advanced;chfield=bug_status;chfieldfrom=2010-12-18;chfieldvalue=resolved;resolution=FIXED;resolution=DUPLICATE;product=EGit;classification=Technology)
were closed.

# Commits

[EGit 0.11 - commits in gitweb](http://egit.eclipse.org/w/?p=egit.git;a=shortlog;h=stable-0.11;hp=v0.10.1;opt=--no-merges)
