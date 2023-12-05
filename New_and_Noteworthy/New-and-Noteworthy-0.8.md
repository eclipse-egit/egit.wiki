# Import Git Repository Wizard

The Import Git Repository wizard was improved.

![Image:Egitimportwizard1.png](New_and_Noteworthy/images/Egitimportwizard1.png "Image:Egitimportwizard1.png")

![Image:Egitimportwizard2.png](New_and_Noteworthy/images/Egitimportwizard2.png "Image:Egitimportwizard2.png")

# Git Repositories View

There's a new **Git Repositories** view that you can...

- Import local and remote projects
- Checkout and manipulate branches
- Checkout and manipulate tags
- Add and remove remotes

![Image:Egitrepositoriesview.png](New_and_Noteworthy/images/Egitrepositoriesview.png "Image:Egitrepositoriesview.png")

# Team Menu Cleanup

The team menu was cleaned up to improved usability.

![Image:Egitmenu-0.8.0.png](New_and_Noteworthy/images/Egitmenu-0.8.0.png "Image:Egitmenu-0.8.0.png")

# Tagging

Now you can easily create and edit Git tags using tagging dialog with is
available in project's context menu under **Team -\> Tag...**

![Image:Egittag.png](New_and_Noteworthy/images/Egittag.png "Image:Egittag.png")

# Merging

Fast forward merging is now supported via the **Team -\> Merge...** menu
option.

![Image:Egit-0.8.0-merge.png](New_and_Noteworthy/images/Egit-0.8.0-merge.png "Image:Egit-0.8.0-merge.png")

# Commits

[0.8.1 Changelog in gitweb](http://egit.eclipse.org/w/?p=egit.git;a=shortlog;h=v0.8.1;hp=v0.7.1;opt=--no-merges)

There were 239 commits total!

    22f062a97525fb226df53a89f084455590ecbc68 Update egit help for 0.8.0 from wiki
    4e05b4a52ca736a207918d47eb3574d86089785d Show untracked files per default and remember last selection
    aa6bdc0ec74561d6dfe4808b33a43f1c0b16cb97 Import wizard does not remember last wizard
    322122c5bfc6caeec9f473972f3e3f13e868cc8f Missing Push URI
    8b40dd7bbfdf4616fc8fd78de4fe5d627bc74103 Improve RepositoriesView performance part 2
    f36a6bcfab03302411c5252d01e969b3d305cbe8 Improve Repositories View performance
    e95f902028ec951373ffd41d9c566784edd5afbf Show untracked files per default and remember last selection
    65ca23e9c88ff9133f2c82edf2e013f08caf52d4 Import wizard does not remember last wizard
    1847f0e407db2c4dad9a24efcf095345ce08ff8f Git Repositories View: fix label provider
    bffa90afba564cabdfaf4df28c6f76d6e325084d Missing Push URI
    0f8149398cfd8e69d8f0c38f027367aec8de36a8 Git Repositories View: Refactoring first part
    b712ffc216fc3cfc07c2f5f2580f42081f31b260 Fix occasional failure of UI Test GitCloneWizardTest.alteringSomeParametersDuringClone
    be831ab3e4cb891a66275af43f847881ad141509 Fix failing SharingWizardTest.shareProjectWithNewlyCreatedRepo
    17a39091e77b09d99f8cdfccb6e03dee613db177 Specify the Gerrit Code Review URL in our IP log
    65f5bc3c353ea5d18a19a8d2c443e164126d7c60 Denote EGit consumes JGit in the project IP log
    2193487c801e30bd19d6270c30f8db9592c82798 Update cache of IPzilla CQ 3905
    8dcf9d3a2bd2d43f0b2a12cbf72d3f16c42b797a RepositorySearchDialog: String Externalization
    eb8f1fc2b0114a2265fc0f85879e53095729810a Update EGit eclipse help from wiki
    5124817f11eace98f93c958a021a62299a97cf74 Project org.eclipse.egit.doc does not need Java nature
    1c73580631c11fb76b8b73ec4e037b303e2a5a67 Fix SWTBot test: Use ceiling directory
    506fb7a70eee7f970682e9218d599ea63bd0d88d Extract public class RepositoryCache from GitProjectData
    cae637132264628a5fea9eee0da9ee9f637d63be Make dependency on wikitext bundles optional
    bfd39f56a8a02a8ae7161f4e802eaea3e4ad96b1 Fix RepositorySearchDialog
    1011684072b4197c755437276395a2fb74271999 Label texts should use sentence case
    b3f840546e658cece2566b9aaae7e0d61676da2a Add mnemonics to menus
    4242abcccf7e1ad8f8e551847436cc43fc7ff59f Fix missing support for monitor == null
    8ed98b6d0cd30d8e7b135ddc92650150b446c6d5 Fix JavaDoc in IEGitOperation
    1f4145c15d84ac4bdbedf5268f1393ef84c32301 Use latest wikitext for help generation and add additional wikis
    62e5fc7e91c88329a6a42150873bbecb3e1eacc7 Retrieve wikitext jars via OSGi dependencies and maven
    4e4fd9228e380be07b0b2a469db268d6da213b69 Silence a javadoc diagnostic with Eclipse 3.4
    82e635ddb1d128af014ff20ccabdd23aa755ea67 Make FilteredCheckboxTree compatible with Eclipse 3.4
    4462355dd3a380603618c3e411818a12723eada3 Improve JavaDoc of IEGitOperation
    070b2a2476973a1ed41dcff94fc41e5ad36bc528 Fix compare error by checking if blob is contained in commit
    b597b37eb3df451d292eb4dbe7be63e2db7cec04 Improve layout of tagging dialog
    055dec2839120054cf2d09c280c141b751e8dee1 Dialog improvements with TitleAreaDialog
    f8c5aa5fb0f5fbd6d256025ca796df28307eb72f Use a FilteredTree in BranchSelectionDialog
    ee7102ae080ab23043392ddeee8c307e12e52708 Handle InvalidMergeHeadsException
    567f2c0ef7e710482fe8d3e2bd2bd0079c1d6132 'Label Decorations' preference page has conflicting mnemonics
    8ada6f7964642ea8ce50c42eaa5ecc1e234e36f6 Add action to trigger (fast-forward) merge
    6a8ab1f3a134fae58bd0ead134bbf967efa2fd5c RepositorySearchDialog improvements
    650702404a06f86bce81b1d105ffc70ec429f9cf Add tag icon for tags in tag list in CrateTagDialog
    14cae3d9a9f1035fe0fa5c97ac0d8814c9ae61e8 Git Repostiories View: add context menu for fetch and push wizards
    66f36df9dbf5b66ec895f6e7666d3c2ac765b805 Perform commit in a Job
    b730359800c584e38b4ab760162ad126190d9134 Add new icons for track and untracking changes.
    33f07156af028c503e44c862c28bfa1c4ebde70f Better icon for assume unchanged action
    744b76f97bca077a1b72480c03ae52af65024794 Git Repositories View: use the new, cool icons
    55fb47b3e942fc7597bbac0b2c0b5bde8aea9cfc Remove Unused Texts from UIText.java and corresponding properties
    3bd2fe4a18c56cab78edd1acc02952fe818ae9ae Git Repositories View: avoid parallel scheduling of auto-update job
    7fba8802f7729dfd5fd08c1d5528d559bf529f5c Icon and menu cleanup
    48f56df8ecd4f9dd9974c04ef845b271cf5d6560 Git Repositories View: Simple fetch and push
    bee5f15ae49d779ad68c0a083f1bbc0ff577c574 Change UIText.java so that "Find Broken Externalized Strings" works
    051a8c779ac2fd7ad95373f10555d4a513968bff Git Repositories View: auto-refresh
    0dd8734e72664d0d76b1fee70ac5ed79eaaf9b69 Git Label Decorations of "detached" HEAD
    1a79075decfcd6c6a0658eac4ed56f312472d7f6 Git Repositories View: fix Branch Creation page
    3efda97cee7e59041be6d1ef72dd0109b77698db Add a SWTBot test case for the sharing wizard
    3813c0d8461221ad482270369791cd79a89d4c1a BranchSelectionDialog: allow check-out of tags
    0c47dcbd35cae80f9a54847fbc17f49c2b65f65a Prevent NPE when comparing an untracked file with the index
    da8d749c2d0f9ea284ee0ec57434da9dff964321 Git Repositories View: allow tag check-out
    7c48242225178bbd879149e61423a036574f9206 Improve error validation in the patch wizard
    2c4ebe3d2196ab28b5f72505f571cc18fd02e098 'Git' property page does not need 'Default' and 'Apply' buttons
    df6aff2361256f113da4dbead00d286afec560a0 Improve the patch wizard's text and image enhance its presentation
    ae6f42aa91329d807e177cdabe05216049ed9d19 Precheck selected files in the commit dialog
    f82d1a0dbfde2fa2ce5d971773a554ee694ac408 Ignore secondary mouse clicks in the 'History' view's hyperlinks
    6b6c3ca05a66811b4910267549d1a5b90bd7620a Relax constructor parameters of EGit operations
    708aa2d18f58c7a9655045b6fe5d0483fde89e6e Add tagging UI support
    3f61491eeb40bc79cf987d859d3b035ef854bc46 Git Repositories View: Bare Repositoy Support
    2196fe73844331f47f639fdb77a36439a13feed3 Fix NullPointer in "Compare with each other"
    3732f71825b37cd7ecbcc8a7fb6bd9398ef74cbe History View: sub menus for reset and quick diff
    197081cb54a34e2f79c0f33cfafebebc7b23c65e Git RepositoriesView: fix Label Provider
    23e4fb93d940d1c255cd7ee264f2124f6b3d82bf Removed checkedItems field from GitProjectsImportPage
    796e58c0c00f45d77f7eefcc3acdbd8deed45293 Remove dead code from ProjectRecord and GitProjectsImportPage
    e1b0a72f34ed00da4f66397edd4f044cef477a27 Refactored GitProjectsImportPage
    4397edb6478e768ed6474c6d622a22edac69e20d Branch Selection Dialog UI improvements
    2dbf8ddec4a9a59954a68b7bccdfd089ef84886f Show "Create Patch..." context menu entry in history view
    e24ab3ac9be848ea128504faad170076e244d100 BranchOperation: fix checkout for tags and remote branches
    5c690b6a2b337d467f7e47b69fd960a1c11d987c Use jgit p2 repository to resolve jgit dependencies
    da5400afbea8ab8d7c1cd687228808ddf5c81506 Move UpdateJob to UpdateOperation
    7e3268348f221ba552c389f8f4d0f710ec459f51 LabelDecoration should show ellipsis if HEAD is on a commit
    c4f9269f4c6e9a14e2150975afc71e3dd37a0b3e Replace org.apache.log4j package import by bundle dependency
    eab858938a0862036fda1063c2d997766a557838 Fix RepositoriesViewLabelProvider
    127d9e0fcb7cb8c76f6929d1205bf613912874bc Action Reactoring (AbstractOperationAction)
    8b4445cbcf97c1f11c54a9828924c1c3beba0362 RepositoryTreeNode: fix compareTo() implemenation
    92136a31eca6ef4dbbe330dabefbc696b2104045 Prevent leaking of SWT menus in the 'Git Repositories' view
    5275585476adf85d8cd88f81ba5f05e04c65b5cf Git Repositories View: Allow to "remove" multiple Repositories
    29cfc78d5011ec409993d539cec0ef890f227381 Prepare EGit for the new State MERGING_RESOLVED
    a85e2ec04c4d7573e55cad0ff549c9defbff5a62 Revert "Prepare EGit for the new State MERGING_RESOLVED"
    dd4a8c44bb201fb58c6031ff9324beb817e9bb9d Prepare EGit for the new State MERGING_RESOLVED
    98079a73da8134b142f8da8108bcccfb572815e4 Replace getWorkbenchWindow().run by using a Job
    02c53b21e7fb4e6e7980fa2538b385278b1a52e0 Add '+' to CloneGitRepository Icon
    3d899a865d64b6323d011e94e15a9d67780e35f9 Cleanup the RepositoriesView toolbar
    3643937dec912c8da636e659c75b587b2bcd3d19 Improve DiscardChangesAction
    de6da8e38d81eba100149e2d9e37326d2e0f9f43 Git Repositories View: remove "Existing Projects" node
    b39c6c7c2d385ff4efb9fe31878f286bc2519c04 Git Repositories View: CloneGit Icon
    a4a605f089eac37b2a455f9fe84ce21caf6f0f03 Fix UI Tests for Git Clone
    c6131060d3d53c9179b432689a8f49c12db7ea4b Import wizard must not open with error
    7b8a1c1f0462dabc5534b33e7afe61045bede366 Git Repositories View: Copy/Paste support
    efa8d43adc065ce72910ee3555fb65a3782f5c1e Git Import Wizard
    66c61a03b68b55cea804e7c50da57e3243e3eafc Execute ResetOperation in Workspace Runnable
    081d1fa7d90b2e2060b8fe7ac6cc945dbca868a9 Git Repositories View: add CollapseAll action
    aa567cfa0df523e8efa26890667fcad6a65d7f76 Make clear that "Delete branch..." will delete forcefully
    dc3d86dc85d13db9ed85fe2b0661e9241a9bef8c Branching in RepositoriesView
    8eda3682075649af39f9d38ea928f04b31bf3394 Fix remaining NLS issues
    ecbcfec5e7062d87dcc25eea33972c1805aca87f EGit operation / action refactoring
    30235a88e38ab0483798b2e21d62dc76620af152 Remove usage of unpublished API's in org.eclipse.egit.core
    a29fc6296deb5c618d4d77b8eda347e8bb2aa4cf Git Repositories View: Import Projects
    3df7ba98998c99b87ff94e7599bddbf1b951931f Enable import of empty Git repositories
    1e92a6cf8211a799a20dd8035a65413b6824eed7 Remove references to internal types in ShareSingleProjectCommand
    1050aaa653d3e7aebdbc4018dcb83a9a75901157 Reorganize Git Repositories View tree
    6460390d3e8f78f795e3b57850eeb1aaaafd7eda Fix broken 'Show In' feature for 'Git Repositories' view
    373162511e9b12060fef0092359835f407441a90 Improve error handling in EGit UI
    55a334b3018ed0db1335c8857e13153cb2f46361 Make the org.eclipse.core.test bundle a fragment bundle
    e494ea152d0f0663d3004ab5638ff85ac2654671 Fix EGit history handling code to consider IAdaptables
    3f46d0e30fb3c9a35304474a59a016c5f47dda84 Fix NPEs being thrown on tree selection in the reset dialog
    e0a3a9f3405712a68b2cbd35edc2edce27df7070 Remove references to internal classes in GitProjectsImportPage
    d47b006c5269bb9427baeec129ed3f8e9b0aaa57 Missing perspectives for "Show In Git Repositores View"
    cc0071422e4593bae7422bb60ba1f4fe3f8315e6 Exception handling: make sure to retain stack trace
    aab83866fee0b24946e74197b5aa02f55aa28c9a Add repository name to Git Project Label
    0246fb55eaf82eea8c9a8b9836077b1e95ee5413 Update manifest metadata to be compliant for Helios
    2e5efb7cbc8c92366dc9a319ddad2fbca3227a3f Cleanup the EGit feature name
    4e2420c50eb41d54fd258b6d30f2c4c4009bedab Branch checkout: add progress monitoring
    cd5d7c723112558b5918d628486400aa9af8b014 Remote configuration wizards
    4eba4bd50103d65bdb88755b4d0bea6581b4ea79 Team Context menu cleanup
    023af6c1bbcb896085b73250efb53370f1c1e618 Clean up error handling
    ce2477db86e4ee2131fe1565c6ef65bb4b1efe21 Fix error handling in some actions
    70353242991531860eb1ac930caeea00d02d4697 'Repositories' view should use IOpenListener
    da053e043f3224c714774746f1f3aa9f639e3fe1 Tycho build for org.eclipse.egit.ui.test
    974c5c47687dccbed6b0fe88b7025c8e1363bc42 BranchSelectionDialog fixes
    2a37cbe8457669294d7bdd2e930f5f7cb0fc88bb RepositoriesView: use the GitImportProject wizard
    d94684dfa0313def9a9b5afdefc0b5e3af6e6350 Fix selection handling in AbstractOperationAction
    9d8b3265b54dd58c4b27fbcc9dc6e4479a062948 NPE upon Team->Show in Git Repositories View
    51a958c6c1640fe692960d3b0e25e33bc6f5a940 Editor tab switch should update GitRepostoriesView
    8a770e3e9eb25689949495f5cc08f2dacf89ad5c NullPointerException during Push
    6ec8efd703c3b5dd1bc7f423b6dabc41fcb1ee13 Cleanup: remove methods from Activator
    345976fa143cf8e0b8d0fe8a6edf59df835faae8 Graphical tags in history view were not correctly aligned
    59b6c95492a13e818b6eb90d4427211586803700 'Repositories' view should not show scroll bars unless it has to
    c8b269d4980d74ee3d53a0a24c17b6eb72e9c779 Update license to be consistent with Helios requirements
    b83aa3d33b581b2d92f043a92b953f1f329ad289 Remove an extraneous border from 'Git Repositories' view
    e9e5ba4bcbb8180098f0ff8f3258ed29e019ef84 Implement compare mode toggle in history view
    74396f6f925731980015a2b7003872f7178b9218 Sort the files/folders of the 'Git Repositories' view
    ebbaf062ba76916d2de47b91f5e12a68a2ad3a5f Correct the alignment and sizing of the dialog's buttons in the branch selection dialog.
    21fe73b3c4a6449a5c59ac621c2abda3159823f2 Dispose of any instantiated images when the label provider is disposed (bug 309601).
    3236fe48a1b7b54124b6a11c187b3f1910a60e06 Don't eagerly prompt the user with an error message when creating or renaming a branch.
    cbcf8aa05b08802b0c8af5c6432d53789c3f928b Do not add untracked folders if they are ignored
    217eb828b6de8e37f02cf83f4a7de27679e33e30 Fix leaks of SWT Color instances
    12ac70d514fa3282b73a51c31c63e079b0d59edf Prevent the user from selecting an invalid branch/reset target.
    51b7b4939c2032495438d4827805c2f6453adbe7 Do not eagerly schedule refresh of the 'Repositories' view
    f1a34af3e12ab7d1102c87c7d528cd978b8264b8 Replace deprecated IPluginRegistry calls with newer and simpler calls
    d7a82f81e3d6d2a51a89a015cd9dea8137d8db1e Remove a forgotten merge marker
    1787ca23b9ff80a66e86d22fbc302726057001f5 Show repository name in Git history view
    eba644c59a1255dec0988cc542e1f4589072515f Fix focus bug in Repository View
    46d41a307c2f768ec91591a94ece1d73ee04cd41 Fix bug in Import Git repository wizard
    4abb6aaf8e5cc619ad164fd04b053622504a6dbe Fix refresh bug in name of GitHistoryView
    00367bd73500790047d985a0361e6a4222329ae9 Show untracked files in commit dialog
    9f5f21d7824975b7fc09a0bf4f9e2571a68855c4 Make right side of compare editors non-editable
    254847a93c6bfb4b5058c70a7874aef8036a5ef1 Add a new action "Compare With -> HEAD"
    03499e9cd2bbb17551ce4abdcbbec94a41ec119a Fix incorrect editor updates with changes from diff-viewer
    e6c6a043b848497a24fc9278d0a5c099cb4de3c6 Fix history view context menu
    9a3c2433a75c8da0350b889ef7499c2a86a10e98 Implement view revision action in history view
    bdfbb0e9dcfe40f6a86e04070d2e3c0eb7a0d462 Avoid race in GitProjectData repository cache
    af6b4e2fb50a8b04318b1547d5cb7a2284a04835 Avoid Exception construction in utility method
    c1dd74cd0a0ad89514641aea81bb9a3bfbbdb50c Shorten SHA-1 hash in label decorator to 6 characters
    8b40c33ed853c0a0c97f012652d51cde93c15acc Update build to use Tycho 0.8
    55143110f07bcae252c59c1b695a5790df2f40eb Fix error handling in actions.
    2bdb0b8562fb54f9c81322bd3f996d8e1a80f9c0 Refactor obsolete indirection in RepositoryAction.
    53497e07b0b916080262cb76842f0a20250ead26 Egit Push uses wrong URI/RefSpec
    4d36cdb22fd3ca6880e5fb3f299e533e78323d8d Remove never used parameter
    a692ce8b504c7062120476a334a8d434ce5bafdd Make tracing 3.4 compatible and plug-in local
    dcd931cb2f0d39bb9cfbb4d2206fe08e34eeaed9 Create index diff only once per repository
    895dde83f07e7dcf00d0df2c240369cae63f76cb Externalize strings / add NON-NLS comments for technical strings
    535bddafbce397aec062aa4e94cb9cc4d3fcf8f2 BranchOperation: check for HEAD is too late
    eeed2a866c079d2c2b56e991b31eba49a22d9f52 Add option to replace selected files with version in the git index.
    fa399997ef16bd27e616400af88c619e34b674ad Removed uninformative comments (mostly auto-generated non-Javadoc comments)
    b56662e4d430752f87b7c27eacb40fcd3c7a7599 RepositorySearchDialog: border
    afa7727491568ce11a01b0f37ea7eb1b0af29c03 GitRepositoriesView: 3.4 compatibility
    5f0deb8d06452030ff738e5bf9d6afda5a98a3ba EGit plugin not compatible with Eclipse 3.4, use of unavailable FilteredTree constructor
    cd946161e6d7ad1998649e87c37aa5cfacba596c EGit plugin not compatible with Eclipse 3.4, due to JSch dependency
    ac8c7b0306088e73ec85b7f3376cd9479d471422 Add a "Git Repository Exploring" perspective
    c3a03ab557517bc1bc3c40797565ba56de0d8aca Improved reability of GitProjectData class.
    724ceb01f229990ee9527c237e90dfaf8e06f98d Repositories View margins
    686e36359884d673a1a77e2a00ae5f5c643efc6f Make Repository Scanner a system Job
    dfc277a9b2f0d15948f81235b010243f53cee334 Fix unhandled CoreException in BranchOperation.refreshProjects
    0347bbf8ebc36b495916cd5199f58850bd8d92cf NPE during Eclipse shutdown
    77beda4de51a204507a4e22dd01fff4172919e33 Repositories View fixes/improvements
    c132716598dde72ec1c408f0cb6a1555b2805f9a Remember author and commiter in CommitDialog
    1aa2a8552f15015fbbd645689df882981863e0a1 Replace System.out with proper tracing
    b43494e82a187fbd6be96bf4b11cf96da66e1dcb Add Configuration to Repositories View
    14ac3efaab9305704a864903de54c76e33dd4043 Allow to use the repository name in Git Label Decorations
    2059c6f2f13b635c97e5b30d374b824f63ad7524 Qualify post-0.7.1 builds
    6722f079dd0c3a38fc1f4de59a2d71ec56262585 Qualify builds as 0.8.0
    e49f576d207e3d31cdfc02cf57424d16e97ab6a9 EGit 0.7.1
    170a9c6293cfd31e1abd9d42ff7a8dc3edd66d2b EGit 0.7.0
    596961c91c5f782d48ae7f3857bd231033aec73c tools/version.sh: Update OSGi manifest files
    ee944e60a9994cd6f6eb58c0f4be07480a306261 Externalize strings / add NON-NLS comments for technical strings
    560dfb3c27387b81c6a9f14531e75ba5b5a566cd Remove dependency on org.eclipse.ui bundle from org.eclipse.egit.core
    6b3d38accd5f328bfa4d7db581a546c706f0c66e Update EGit help pages from latest version of EGit user guide
    70ea07358d8347c43856b54484c7e9ea06595e91 Implement maven build for org.eclipse.egit.doc
    bc81cc2f99e2f6bd7ae9be4a6d8f0989df4d9111 Decouple org.eclipse.egit.core.Activator from org.eclipse.ui
    f0325b28ed76b4115f3ed2cb2dde57fa2d9af38e Add a "Git Repositories View"
    374af9a268a289429ae1b0c64e14116cff5d3916 Implement Team->Add to Index action
    25f1acdd2f2176380aaac397f69597e3e26c9f0b Add content proposal to Git Wizards URI field
    296a3675df1116bfaff47df141ff6ce1f14c3ec5 Adding a documentation project for EGit
    56f45a8aae30c53c693762e7de339062dffe329a Fix NPE in CommitDialog.getFileStatus() on first commit
    589c30c2e9eb14550cc6063d2a801d2cc9b8bfb5 Changed project import page checkboxtable into a filtered tree.
    4d88f03ad6b97e43712a856f08bc6b45f6ac868b "Local file..." button for Repository import
    de2a3d222c1d2ac52f55995124cac6b0ab4f7c5b Add compare actions to history view.
    bb09d6c3e95336d46eed700a2f1ac31e09f40ccd Fix freeze of repository import wizard progress dialog.
    26150a5165ac69b92ec8a63e7d1deb059c9e7e38 Fix GDI resource leak in CheckboxLabelProvider.
    60285123e6c6c2159048dcabf4f90c113a482630 Fix sharing projects
    8ed301ca1834de6f8a2e5bcfabfc7793a26b49ee Convert tests to JUnit 4 style
    8e5dd91534d9ff876d380c1c77e74aa543f30e93 Implement "Compare with Revision" feature in history view.
    12172bcd4b9aa98b423bcfb5eab3940e63e53a97 Fix error handling in Add to Version Control action.
    058456865a75ff36d85d63105650d3897ee21105 Fix build and test failures
    9aa283fecefe3282bec4a33fbaeeb9f857adaef8 Fix conflicting mnemonics in Reset to and Branch dialog.
    642ee54f56eeb23d904d502dca498548fe8fdb34 Remove ... because no dialog opens.
    f701560d6f08edbf55a3afad2765400ecf1753ba Correct EGit feature localization
    f50c28b7e1d8c6d259e9386c87ed691383ff11de Update manifests to use versioned Import-Package or Require-Bundle
    667f571b266f7c0dab952733c22bb5f029754f44 Fix enabling team operations on project import
    84578a1675f083f6e9c00e796659b53c52445c40 Update build to use Tycho 0.7.0
    ea1935633b9fe21c1f626bdd56cd2897b8c03470 Fix SWTBot test: Open Java perspective
    354453cc5f3840f7d29bf961fc351c0d6bc8556c Stop prompting user to amend previous commit if no previous commits exist
    dbf1fc8a020095b7aa787def10a962967de4934f Remove legacy tag_egit.sh
    edb8bc15907b82c10cba32b45e7974a7ba631acd Point EGit to the same formatting profile as JGit
    81529aace587c12c39807814f860622533b1a65c Adding the epl-v10.html for the egit feature
    4f6371397f0880f6ce4c011eb1c8461fe44f9c53 Create an automatic UI test for the Git Import Wizard
    617a563f9f1c264b123f8c1d01d7518d1f946799 Font and color decoration.
    8482faf44b571d44bafb314419d127f46a5d2257 Document the EGit project information for our IP log
    27974d749fcb9d09d93a17503628b829fc2ebec9 Correct update site URL and move description texts to property file
    38184d3ccc0427c144256c43c25fca75782f495f Add index.html to update site
    75bdcc7756c124adadfa5867b37889f530fa3af1 Clean up description text for plugins
    8ed3fa8a8e71e9783e05092b312e5ebec907a557 Corrected indentation in toplevel pom.xml
    e339c5ca946a4a879de507476c49d36e804459ec Make use of the JGit constant DOT_GIT
    112d70ce450e8f6151f921b102f9b1a41e4ea280 Update EGit to match ref API changes
    3e78b6dd63c5694d07da4e877526afea381acc9f Create an archived update site
    3222bfc4e3e543f93439253e90e7efd6e5c248c2 Add JGit plugin and feature to EGit update site
    1283ddfdfe86adb2586f4d7547273942cd320268 Resolve JGit dependencies via local Maven repository
    0f01d482036afcfeb94b91c8cc534803a8577c50 Fix EGit Tycho build
    79fb72ae22d226de86d53d46d0aa07fcec2c85d5 Adding about.html's for distribution from Eclipse.org
    ab170e9e1f38c9ebd5dce44c5040108911dc0ff4 Show the diff to previous version in history view
    f720d7d774873c35e01a9d6e9bdf9d811be33163 Fix bad title for the branch selection page in the Git import wizard
