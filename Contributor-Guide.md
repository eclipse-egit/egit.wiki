<details>
  <summary>Table of Contents</summary>

- [Communication](#communication)
- [Automated Developer Setup](#automated-developer-setup)
- [Manual Developer Setup](#manual-developer-setup)
  - [Obtaining Sources](#obtaining-sources)
    - [Repositories](#repositories)
      - [EGit](#egit)
      - [JGit](#jgit)
      - [EGit GitHub Integration](#egit-github-integration)
  - [Development IDE Configuration](#development-ide-configuration)
    - [Tools](#tools)
    - [Java Requirements](#java-requirements)
    - [Dependencies](#dependencies)
- [Running EGit from Eclipse](#running-egit-from-eclipse)
- [Builds](#builds)
  - [JGit](#jgit-1)
  - [EGit](#egit-1)
  - [Mailing Lists](#mailing-lists)
  - [Maven Build](#maven-build)
  - [Dependencies and License Check](#dependencies-and-license-check)
  - [JGit Bazel Build](#jgit-bazel-build)
  - [Updating build version](#updating-build-version)
  - [FindBugs and PMD](#findbugs-and-pmd)
  - [Checking for JGit API Changes using API Baseline](#checking-for-jgit-api-changes-using-api-baseline)
  - [Signing and Publishing](#signing-and-publishing)
  - [Creating a release](#creating-a-release)
    - [Release Notes](#release-notes)
    - [New and Noteworthy](#new-and-noteworthy)
    - [Publish to Maven Central](#publish-to-maven-central)
  - [Contribution to Release Train](#contribution-to-release-train)
- [Documentation](#documentation)
  - [JGit](#jgit-2)
  - [EGit](#egit-2)
- [Tests](#tests)
  - [JGit Unit Tests](#jgit-unit-tests)
  - [JGit HTTP Tests](#jgit-http-tests)
  - [EGit Core Tests](#egit-core-tests)
  - [EGit UI Tests](#egit-ui-tests)
    - [During Maven Build](#during-maven-build)
  - [Auxilary testing tools](#auxilary-testing-tools)
- [Bugs](#bugs)
  - [Links](#links)
    - [Filing Bugs](#filing-bugs)
      - [How to file bugs](#how-to-file-bugs)
      - [File a bug](#file-a-bug)
      - [File a bug for a vulnerability](#file-a-bug-for-a-vulnerability)
- [Website](#website)
- [Contributing Patches](#contributing-patches)
  - [Using Gerrit](#using-gerrit)
    - [User Account](#user-account)
    - [Login to GerritHub and OAuth access to GitHub](#login-to-gerrithub-and-oauth-access-to-github)
    - [SSH Keys](#ssh-keys)
    - [Legal Paperwork](#legal-paperwork)
    - [Doing Code Reviews with Gerrit](#doing-code-reviews-with-gerrit)
    - [Using Gerrit with git command line](#using-gerrit-with-git-command-line)
    - [Using Gerrit with EGit](#using-gerrit-with-egit)
  - [Granularity of Changes](#granularity-of-changes)
    - [Branches](#branches)
  - [Coding standards](#coding-standards)
    - [Braces for one-line statements](#braces-for-one-line-statements)
    - [Removing trailing whitespace](#removing-trailing-whitespace)
    - [Use of the "final" modifier](#use-of-the-final-modifier)
  - [Commit message guidelines](#commit-message-guidelines)
  - [License Header](#license-header)
  - [Copyright](#copyright)
  - [Test before submitting](#test-before-submitting)
- [Gerrit Code Review Cheatsheet](#gerrit-code-review-cheatsheet)
  - [Install the commit-msg hook in your repository](#install-the-commit-msg-hook-in-your-repository)
  - [To create a new change](#to-create-a-new-change)
  - [To update an existing change with a new commit](#to-update-an-existing-change-with-a-new-commit)
  - [To compare bulk diffs using Git](#to-compare-bulk-diffs-using-git)
  - [Trigger Jenkins build for a change](#trigger-jenkins-build-for-a-change)
  - [To approve a change](#to-approve-a-change)
  - [To add a reviewer](#to-add-a-reviewer)
  - [Code Review](#code-review)
  - [Submission Guidelines](#submission-guidelines)
- [Tips \& Tricks](#tips--tricks)
  - [Class Loading Issues](#class-loading-issues)

</details>

# Communication

| Channel | JGit | EGit |
|---------|------|------|
| Developer Mailing List | [JGit developer mailing list](https://dev.eclipse.org/mailman/listinfo/jgit-dev) | [EGit developer mailing list](https://dev.eclipse.org/mailman/listinfo/egit-dev)                          |
| Build Notices Mailing List | [JGit build notices mailing list](https://dev.eclipse.org/mailman/listinfo/jgit-build) | [EGit build notices mailing list](https://dev.eclipse.org/mailman/listinfo/egit-build) |
| Reporting Bugs | [File new JGit bug](https://github.com/eclipse-jgit/jgit/issues) | [File new EGit bug](https://github.com/eclipse-egit/egit/issues) |
| User Forum | [EGit User Forum](https://www.eclipse.org/forums/index.php?t=thread&frm_id=48) | |

# Automated Developer Setup

The fastest developer setup for contributing to JGit/EGit is to use the
Eclipse Installer and the EGit project setup to prepare an Eclipse IDE
for JGit/EGit:

- download and unpack the [Eclipse
    Installer](https://www.eclipse.org/downloads/eclipse-packages/)
- start the Eclipse Installer
- select the advanced mode

![<Image:Oomph-01-advanced-mode.png>](images/Oomph-01-advanced-mode.png "Image:Oomph-01-advanced-mode.png")

- if the right most icon in the bottom toolbar of the installer
    rotates, there is an update available for the installer, which
    should be installed before continuing
- if you are behind a proxy, change the proxy settings from the
    toolbar at the bottom

![<Image:Oomph-01a-proxy-settings.png>](images/Oomph-01a-proxy-settings.png "Image:Oomph -01a-proxy-settings.png")

- on the product page select "Eclipse IDE for Eclipse Committers" and
    click "Next"

![<Image:Oomph-02-proxy-product-selection.png>](images/Oomph-02-proxy-product-selection.png "Image:Oomph-02-proxy-product-selection.png")

- on the project page select project "EGit" and click "Next"

![<Image:Oomph-03-project-egit.png>](images/Oomph-03-project-egit.png "Image:Oomph-03-project-egit.png")

- on Variables page accept default target platform, to fine tune
    variables click "Show all variables", click "Next"
- on the Confirmation page click "Finish"

![<Image:Oomph-04-installer-progress.png>](images/Oomph-04-installer-progress.png "Image:Oomph-04-installer-progress.png")

- the installer installs the chosen IDE and starts it, as soon as the
    installer says "Press Finish to close the dialog" you can close the
    installer window
- the newly installed IDE will automatically clone the JGit and EGit
    repositories and configure the workbench for JGit/EGit development.
    You can observe the setup progress in the toolbar, if necessary you
    can reopen the setup wizard by clicking its icon in the status bar

![<Image:Oomph-05-eclipse-progress.png>](images/Oomph-05-eclipse-progress.png "Image:Oomph-05-eclipse-progress.png")

- when the setup finished the IDE should looks similar to this

![<Image:Oomph-06-ide.png>](images/Oomph-06-ide.png "Image:Oomph-06-ide.png")

If you want to improve the EGit project setup, check the setup file in
`tools/oomph/EGit.setup` (in your newly cloned egit repository). You can
find more information about Oomph at

- <https://help.eclipse.org/>
- <https://projects.eclipse.org/projects/tools.oomph>
- <https://wiki.eclipse.org/Eclipse_Installer>
- <https://wiki.eclipse.org/Eclipse_Oomph_Authoring>

# Manual Developer Setup

## Obtaining Sources

EGit and JGit are self hosted in [Gerrit](https://eclipse.gerrithub.io/).
We use GerritHub which combines Gerrit for code review and GitHub for
authentication, browsing, wiki and issue tracking.

You can browse the repositories on their GitHub mirrors:
[EGit](https://github.com/eclipse-egit/egit),
[JGit](https://github.com/eclipse-jgit/jgit)

### Repositories

To develop EGit, the EGit and JGit repositories are needed, the others
are optional. To develop JGit, only JGit is needed.

#### EGit

```
git clone https://eclipse.gerrithub.io/eclipse-egit/egit.git
```

This is the Git integration for Eclipse IDE, where the standard EGit feature is
developed. It contains the code for the UI and Eclipse integration.

#### JGit

```
git clone https://eclipse.gerrithub.io/eclipse-jgit/jgit.git
```

This is the Java implementation of Git used by EGit, for working with
Git repositories.

#### EGit GitHub Integration

**Moved to Mylyn:** EGit also provided tools for integrating with GitHub
and Mylyn tasks. They were moved to Mylyn in Eclipse 2023-06, see
[mylyn.egit](https://github.com/eclipse-mylyn/org.eclipse.mylyn/tree/main/mylyn.egit).

## Development IDE Configuration

Download and install the Eclipse package "Eclipse IDE for Eclipse
Committers" or "Eclipse for RCP and RAP Developers" from here, if you
don't already have it:

<https://www.eclipse.org/downloads/packages/>

### Tools

To install all the necessary tools to work on EGit/JGit, there is a
[egit-developer-tools.p2f](https://github.com/eclipse-egit/egit/blob/refs/heads/master/tools/egit-developer-tools.p2f)
file which you can use as follows:

- File \> Import \> Install \> Install Software Items from File
- Browse...
  - Go to the location of your egit repository, open the *tools*
    directory and select *egit-developer-tools.p2f*
  - Alternatively, if you only want to contribute to JGit, download
    the file from the above link and select it
- All the items you don't already have should be selected
  automatically
- Finish the wizard
- Restart

### Java Requirements

As of 8.0 EGit and JGit require at least Java 25. Since pre-built
Eclipses prior to Eclipse 2026-09 (4.41) were shipped with Java 21
JVMs, EGit newly requires [Eclipse Platform 4.41
(2026-09)](FAQ#Which-versions-of-Eclipse-does-EGit-target) at least.

Since 7.0 EGit and JGit have Java 17 and [Eclipse Platform 4.28
(2023-06)](FAQ#Which-versions-of-Eclipse-does-EGit-target)
as minimum requirements, so dependencies to newer Java and platform
versions must be avoided.

Since 6.0 EGit and JGit have Java 11 and [Eclipse Platform 4.17
(2020-09)](FAQ#Which-versions-of-Eclipse-does-EGit-target)
as minimum requirements, so dependencies to newer Java and platform
versions must be avoided.

We are using *API Tools Environment Descriptions* (see changes for
[JGit](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/4785) and
[EGit](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/4365)) to
facilitate detecting code which isn't working on Java 17. If you
followed the instructions in the *Tools* section above, the necessary
descriptions should already be installed. Otherwise install *API Tools
Environment Descriptions* from the release train repository, see
[Installing Execution Environment
Descriptions](https://github.com/eclipse-pde/eclipse.pde/blob/master/docs/Execution_Environments.md).

### Dependencies

After importing the EGit and JGit projects in Eclipse, they will not
compile due to missing dependencies. Set a Target Platform to fix this

![EGit-Target-Platforms.png](images/EGit-Target-Platforms.png "EGit-Target-Platforms.png")

- Open the *org.eclipse.egit.target* project
- Choose the *egit-<version>.target* file matching the version of your
  Eclipse platform (e.g. 4.21 for 2021-09) and open it (this may take
  a while as it downloads the indexes of the p2 repositories the
  target platform refers to)
- In the resulting editor, click on the *Set as Target Platform* link
  at the top right (this may also take a while since it downloads the
  dependencies)

After that, the workspace should build cleanly. If not, try Project \>
Clean... \> All. If this also doesn't help open Preferences \> Plug-In
Development \> Target Platform, select the checked target platform and
click "Reload..." this will flush PDE's bundle cache and re-download the
artifacts listed in the target platform.

There are different target definitions, one for each version of Eclipse
that EGit supports. The one you select will be the one that is started
if you want to try out a feature or bug fix.

You can always switch between them to test on different Eclipse
versions. E.g. when you are developing some major UI functionality, you
should try it with the oldest supported Eclipse release to make sure it
doesn't depend on API that is only available in later versions.

# Running EGit from Eclipse

Now that everything builds, the next step is to run an Eclipse instance
with the EGit/JGit code of the workspace:

- Right click on the *org.eclipse.egit.ui* project
- Debug As \> Eclipse Application

This should create a new launch configuration and start a new nested
Eclipse instance in debug mode. The created launch configuration can be
edited, e.g. to change where the workspace of the nested Eclipse should
be located.

The launch configuration can also be used in normal (non-debug) mode of
course.

Also see the
[reference on eclipse application launchers](https://help.eclipse.org/index.jsp?topic=%2Forg.eclipse.pde.doc.user%2Fguide%2Ftools%2Flaunchers%2Feclipse_application_launcher.htm).

# Builds

The central EGit and JGit builds run on the Jenkins build infrastructure
provided by the Eclipse foundation.

- [EGit Jenkins instance](https://ci.eclipse.org/egit/)
- [JGit Jenkins instance](https://ci.eclipse.org/jgit/)

Prerequisites for the Maven build are

- since 8.0, Java 25 and at least Maven 3.9.9. Uses Tycho 5.
- since 6.7
  [(#201773)](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/201773)
  Java 17, still compiled for Java 11, required by Tycho 4.0 used to
  build OSGi artefacts
- since 6.0 Java 11
- older versions need Java 8
- [at least Maven 3.6.3](https://maven.apache.org/download.html)
- see [settings.xml reference](https://maven.apache.org/settings.html)
  on how to do basic Maven configuration
- if you want to learn how Maven works start reading
  [the Maven Getting Started Guide](https://maven.apache.org/guides/getting-started/index.html)

## JGit

- JGit can be built using Maven or Bazel
- use Java 17 to run the JGit build, it's compiled for Java 11 but
  Tycho 4.0 used to build OSGi artefacts requires Java 17
- JGit packaging projects (Eclipse features and p2 repository) are
  built using Maven and Tycho.

## EGit

- EGit is built using Maven and Tycho.

## Mailing Lists

If you're interested in following builds, please check out the following mailing lists:

- [Subscribe to jgit-build@eclipse.org](https://dev.eclipse.org/mailman/listinfo/jgit-build)
- [Subscribe to egit-build@eclipse.org](https://dev.eclipse.org/mailman/listinfo/egit-build)

## Maven Build

To build JGit or EGit versions \<= 5.12.0 maven must be run using Java
1.8. Ensure that environment variable `JAVA_HOME` points to a Java 1.8
installation.

EGit versions \>= 5.12.1 and \< 6.0.0 can be built with any Java \>=
1.8, but the build uses [maven toolchain](https://maven.apache.org/guides/mini/guide-using-toolchains.html)
definitions. To run a local EGit build for these versions (including the
'master' branch, i.e. EGit nightly), you need to have a local file
**`~/.m2/toolchains.xml`** providing at least a JDK toolchain definition
for "JavaSE-1.8":

```xml
    <?xml version="1.0" encoding="UTF8"?>
    <toolchains>
       <toolchain>
          <type>jdk</type>
          <provides>
             <id>JavaSE-1.8</id>
             <version>1.8</version>
          </provides>
          <configuration>
             <jdkHome>/absolute/path/to/jdk1.8</jdkHome>
          </configuration>
       </toolchain>
       <toolchain>
          <type>jdk</type>
          <provides>
             <id>JavaSE-11</id>
             <version>11</version>
          </provides>
          <configuration>
             <jdkHome>/absolute/path/to/jdk11</jdkHome>
          </configuration>
       </toolchain>
    </toolchains>
```

The `jdkHome` directory is the one that contains the `bin` directory in
which there is the `java` executable.

Also include a definition for a Java 11 toolchain as shown above.

- EGit versions \>= 6.0.0 require at least Java 11 to build, and
  require a Java 11 toolchain definition for running the tests.
- EGit versions \>= 6.6.0 require at least Java 17 to build, and
  require a Java 11 toolchain definition for running the tests.
- EGit versions \>= 8.0.0 require at least Java 25 to build, and
  require a Java 25 toolchain definition for running the tests.

- JGit versions \< 6.0.0 with maven require running maven with Java
  1.8 in all cases.
- JGit versions \>= 6.0.0 with maven require running maven and
  compiling with at least Java 11.
- JGit versions \>= 6.6.0 with maven require running maven with at
  least Java 17.
- JGit versions \>= 8.0.0 with maven require running maven with at
  least Java 25.

- Due to a [limitation of Tycho](https://wiki.eclipse.org/Tycho/How_Tos/Dependency_on_pom-first_artifacts)
  it is not possible to mix pom-first and manifest-first builds in the
  same reactor build hence the pom-first JGit build has to run
  separately before the build for the manifest-first JGit packaging
  project.
- The local maven builds must share the same local Maven repository
  otherwise dependencies between these builds cannot be resolved.
- To run the build behind a firewall follow
  <https://maven.apache.org/guides/mini/guide-proxies.html>
- To run the JGit maven build on a *case-insensitive* file system, you
  might need to suppress javadoc generation if you get an error "class
  IO clashes with package of same name". Use
  `mvn clean install -Dmaven.javadoc.skip=true` instead of plain
  `mvn clean install`.

Complete build sequence for a clean build (assuming $M2_HOME/bin is on
the path and local Maven repository at \~/.m2/repository):

```bash
[~/src/jgit] $ mvn clean install
[INFO] Scanning for projects...

[~/src/jgit] $ mvn -f org.eclipse.jgit.packaging/pom.xml clean install
[INFO] Scanning for projects...

[~/src/jgit] $ cd ../egit

[~/src/egit] $ mvn clean install
[INFO] Scanning for projects...
```

The EGit build uses the JGit p2 repository to resolve jgit dependencies.
For local builds the build assumes that egit and jgit source trees are
located under a common parent folder. If this is not the case the path
to the jgit p2 repository has to be injected via system property:

```bash
[~/src/egit] $ mvn clean install -Djgit-site=`path/to/jgit/org.eclipse.jgit.packaging/org.eclipse.jgit.repository/target/repository
```

The Jenkins build uses (for SNAPSHOT builds):

```bash
[~/src/egit] $ mvn clean install -Djgit-site=https://repo.eclipse.org/content/unzip/snapshots.unzip/org/eclipse/jgit/org.eclipse.jgit.repository/${JGIT_VERSION}/org.eclipse.jgit.repository-${JGIT_VERSION}.zip-unzip/
```

If you wan to build EGit for a specific Eclipse platform use the
corresponding EGit target platform. For instance, to build for Eclipse
4.42 (2026-12), use the `egit-4.42` target platform:

```bash
[~/src/egit] $ mvn -Dtarget-platform=egit-4.42 clean install`
```

See the contents of bundle `org.eclipse.egit.target` for the available
target platforms.

Upon a successful build, a p2 update site should be generated inside
`egit/org.eclipse.egit.repository/target/repository`. If not, make sure
the target platform has been downloaded from within Eclipse
(Windows\>Preferences\>Plug-in Development\>Target Platform). The
default target platform defined in the maven build is currently Eclipse
4.41 (2026-09). If you skip setting the system property `target-platform`
the target platform for Eclipse 4.41 will be used. EGit built with that
target platform can run on any Eclipse \>= 4.41. If you choose a higher
target platform, the EGit produced may not run on Eclipses older than
the target platform version.

## Dependencies and License Check

We use the
[dash-licenses Maven plugin](https://github.com/eclipse/dash-licenses#example-maven-plugin)
to check the license of 3rd party dependencies. See the
[Eclipse projects handbook](https://www.eclipse.org/projects/handbook/#ip-license-tool).

On the master branch with the following changes the maven build is now
running the license-check automatically

- [jgit](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/196333)
- [egit](https://eclipse.gerrithub.io/c/eclipse-egit/egit/+/196335)

A summary of the check results is written to the *target/dash/summary*
file. Dependencies which need to be vetted are marked as *restricted* in
this file.

It will fail the build if any dependency needs to be vetted:

```bash
13:35:57  11:35:57 [INFO] --- license-tool-plugin:0.0.1-SNAPSHOT:license-check (license-check) @ egit-parent ---
13:36:10  11:36:09 [INFO] Querying Eclipse Foundation for license data for 299 items.
13:36:10  11:36:10 [INFO] Found 246 items.
13:36:10  11:36:10 [INFO] License information could not be automatically verified for the following content:
13:36:10  11:36:10 [INFO]
13:36:10  11:36:10 [INFO] p2/orbit/p2.eclipse.feature/org.eclipse.emf.ecore/2.23.0.v20200630-0516
13:36:10  11:36:10 [INFO]
13:36:10  11:36:10 [INFO] This content is either not correctly mapped by the system, or requires review.
13:36:10  11:36:10 [INFO] Summary file was written to: /home/jenkins/agent/workspace/egit.gerrit/repo/target/dash/summary
13:36:10  11:36:10 [ERROR] Dependency license check failed. Some dependencies need to be vetted.
```

If that happens run the build again locally and provide a
[gitlab token with scope "api"](https://gitlab.eclipse.org/-/profile/personal_access_tokens) to
automatically create review requests for the IP team:

```bash
mvn clean install -Ddash.iplab.token="<gitlab token>"
```

Then wait until these requests have been approved.

You can set the option *dash.skip* to skip the license check:

```bash
mvn clean install -Ddash.skip
```

## JGit Bazel Build

Since Gerrit is built using [Bazel](https://www.bazel.io/) a Bazel build
was also implemented for JGit. This simplifies working on Gerrit
features which also require changes in JGit.

- [Install Bazel](https://www.bazel.io/versions/master/docs/install.html)
- [Install Bazelisk](https://github.com/bazelbuild/bazelisk)
- To build all libraries run

```bash
bazelisk build :all
```

- The following test labels are supported: api, attributes, dfs, diff,
  http, lfs, lfs-server, nls, notes, pack, patch, pgm, reftree,
  revplot, revwalk, storage, submodule, symlinks, transport, treewalk,
  util
- To run all tests execute

```bash
bazelisk test //...
```

- To run specific tests, using labels:

```bash
bazelisk test --test_tag_filters=api,dfs,revplot,treewalk //...
```

- to rerun all tests ignoring cached test results execute

```bash
bazelisk test //... --cache_test_results=NO
```

- to set number of concurrent test runs

```bash
bazelisk test //... --jobs=4
```

- to debug a test run

```bash
bazelisk test --test_output=streamed --test_filter=`<fully qualified test method> <test target>
```

e.g.

```bash
bazelisk test --test_output=streamed --test_filter=org.eclipse.jgit.api.GitConstructionTest.testClose //org.eclipse.jgit.test:org_eclipse_jgit_api_GitConstructionTest
```

- to configure loggers for test runs edit `org.eclipse.jgit.test/tst-rsrc/simplelogger.properties`,
  see the [slf4j SimpleLogger documentation](https://www.slf4j.org/api/org/slf4j/impl/SimpleLogger.html)
- to run tests repeatedly use

```bash
bazelisk test --runs_per_test=3 <test target>
```

- since 5.4.0 builds run with [the errorprone static
    analyzer](https://github.com/google/error-prone) by default. If you
    want to enable it for older JGit versions execute

```bash
bazelisk build --java_toolchain //tools:error_prone_warnings_toolchain :all
```

### Updating dependencies

Since [change 1230731](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/1230731)
the `MODULE.bazel.lock` file needs to be explicitly updated when updating
dependencies in `MODULE.bazel`. To update the lockfile explicitly, run:

```bash
  bazelisk mod deps --lockfile_mode=update
```

Note that the Bazel build does not yet support building JGit OSGi
bundles, Eclipse features and the p2 repository which are required to
install JGit in Eclipse.

## Updating build version

use the tools/version.sh script to update the build version in all build
files, e.g.

```bash
./tools/version.sh --snapshot=6.8.0-SNAPSHOT
```

## FindBugs and PMD

As part of the build, JGit and EGit run FindBugs and PMD to find issues.

- [JGit FindBugs Results](https://ci.eclipse.org/jgit/job/jgit/findbugs)
- [JGit DRY (PMD) Results](https://ci.eclipse.org/jgit/job/jgit/dry)
- [EGit FindBugs Results](https://ci.eclipse.org/egit/job/egit/findbugs)
- [EGit DRY (PMD) Results](https://ci.eclipse.org/egit/job/egit/dry)

## Checking for JGit API Changes using API Baseline

The JGit projects have API tooling enabled. In order to use PDE API
tools to get assistance with maintaining API changes and additions you
need to set an API baseline:

- download the p2 repository for the latest EGit release (which
  includes the JGit artifacts) to a local folder, e.g.
  `~/egit-releases/updates-6.8`, find the p2 repository URLs
  [here](FAQ#Where-can-I-find-older-releases-of-EGit)
  and download the p2 repository of the latest minor release (service
  releases don't change API) using the corresponding link in the last
  column of that table
- in Eclipse click "Preferences \> Plug-In Development \> API
  Baselines", click "Add Baseline..." and define a new baseline (e.g.
  egit-6.8) and point it to the local copy of the corresponding EGit
  p2 repository.
- the API tools will then raise warning/errors for all detected
  problems and provide quick fixes helping to resolve these problems
- see the [PDE API Tools User Guide](https://wiki.eclipse.org/PDE/API_Tools/User_Guide)
  for more details.

## Signing and Publishing

EGit and JGit builds running on the JGit/EGit Jenkins instances are
automatically signed (using the
[CBI eclipse-jarsigner-plugin](https://github.com/eclipse-cbi/org.eclipse.cbi/tree/main/maven-plugins#using-eclipse-jarsigner-plugin))
and published to

- master branch:         <https://download.eclipse.org/egit/updates-nightly>
- latest stable branch:  <https://download.eclipse.org/egit/updates-stable-nightly>

- To enable signing the maven profile `eclipse-sign` must be enabled
  using the option `-P eclipse-sign` in the respective build jobs
  running at <https://ci.eclipse.org/egit/>

## Creating a release

Use the `tools/release.sh` script to create a new release, e.g.

```bash
./tools/release.sh v6.1.0.202203080745-r
```

- release versions have 5 parts
    `major.minor.patch.buildTimestamp-qualifier`
  - since 6.8 we use UTC timezone for the buildTimestamp part of the version number,
    earlier we used EST.
  - qualifier is *m1, m2, ...,* for milestones, *rc1, rc2, ...*
    for release candidates and *r* for releases
- We sign release tags, follow
  [Git Tools - Signing Your Work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
  to set this up on your computer before creating the first release.
- We create all milestones and releases on a dedicated stable branch
  to avoid interference with ongoing development on master. E.g. use
  the stable-6.1 branch for releasing 6.1.0 and subsequent patch
  releases like 6.1.1.
- push the locally created release commit to eclipse.gerrithub.io for review
- wait for the verification build to succeed until it votes +1 on the *Verified* label
- review and submit the release change, then push the release tag to
  eclipse.gerrithub.io
- the CI job will build the release version and deploy it to the
  Eclipse Maven repo at repo.eclipse.org

### Release Notes

We create a release record for each release in the Eclipse project
portal and publish release notes there. We use it to publish release notes.

- [JGit releases](https://projects.eclipse.org/projects/technology.jgit/governance)
- [EGit releases](https://projects.eclipse.org/projects/technology.egit/governance)

### New and Noteworthy

For major and minor releases (e.g. 6.0.0, 6.3.0) we create a New and
Noteworthy page

- [JGit New and Noteworthy](https://github.com/eclipse-jgit/jgit/wiki/New-and-Noteworthy)
- [EGit New and Noteworthy](https://wiki.eclipse.org/EGit/New_and_Noteworthy)

### Publish to Maven Central

Publishing a new JGit release to Maven Central is documented [here](https://github.com/eclipse-jgit/jgit/blob/master/tools/maven-central/README.md)

## Contribution to Release Train

We participate in the [Eclipse simultaneous release](https://github.com/eclipse-simrel/.github/blob/main/wiki/SimRel/Overview.md) and its
[schedule](https://github.com/eclipse-simrel/.github/blob/main/wiki/Simultaneous_Release.md).

The release train contribution for JGit and EGit is maintained in the
git repository

- <https://github.com/eclipse-simrel/simrel.build.git>

in the files

- `simrel.aggr`
- `egit.aggrcon`

Checkout the master branch and update the versions of jgit and egit to
be contributed and the URL of the new version.

**Download Server**

- milestones (version ends with *-m1*, *-m2*, *-m3*) and release candidates
  (version ends with *-rc1*) are deployed on the download server to
  - `egit/staging/<tag name>`
- final releases (version ends with *-r*) are deployed to
  - `egit/updates-<major version>.<minor version>[.<micro version>]`
  - releases on the download server can be browsed
    [here](https://download.eclipse.org/justj/?file=egit).
  - old releases are moved to the [archive server](https://archive.eclipse.org/justj/?file=egit)
  - Committers can trigger archiving [on this page](https://download.eclipse.org/egit/).

All builds are deployed to Nexus.

**Maven artefacts:**

- [jgit maven artefacts](https://repo.eclipse.org/content/groups/releases/org/eclipse/jgit/)
- [egit maven artefacts](https://repo.eclipse.org/content/groups/releases/org/eclipse/egit/)

**p2 repositories**

- [jgit p2 repos](https://repo.eclipse.org/content/unzip/releases.unzip/org/eclipse/jgit/)
- [egit p2 repos](https://repo.eclipse.org/content/unzip/releases.unzip/org/eclipse/egit/)

JGit releases are also deployed to Maven central using Sonatype's OSS Nexus using
scripts located in the jgit repository under `tools/maven-central`.

Open `simrel.aggr` using the [CBI aggregator editor](https://wiki.eclipse.org/CBI/aggregator)
to edit these files. This editor knows the structure of these files and can check their
validity.

Push the change and create a PR, review and submit it when the verification
build job has validated it.

The release train build is coordinated on the
[cross-project-issues-dev mailing list](https://dev.eclipse.org/mailman/listinfo/cross-project-issues-dev).

# Documentation

## JGit

The JGit project generates a project report and javadocs using a Maven
site. This Maven site is deployed to
<https://download.eclipse.org/jgit/site/$%7Bproject.version>. E.g.
<https://download.eclipse.org/jgit/site/4.4.1.201607150455-r/>

Generating the site:

```bash
mvn site:site
```

Staging the site locally under `./target/staging`:

```bash
mvn site:stage
```

If you can connect to build.eclipse.org over ssh (ask webmaster if you
are a committer and need ssh access) you can deploy a local build of the
site:

```bash
mvn site:deploy
```

The site is deployed under
<https://download.eclipse.org/jgit/site/$%7Bproject.version>}

To select the ssh key to use for deploying over ssh add the following
section to your Maven settings.xml:

<server>
    <id>`jgit.website`</id>
    <username>`username`</username>
    <privateKey>`${user.home}/.ssh/id_rsa`</privateKey>
    <password>`{`<encrypted passphrase>`}`</password>
    <filePermissions>`664`</filePermission>
    <directoryPermissions>`775`</directoryPermissions>
    <configuration></configuration>
</server>

Password encryption for Maven is described in
<https://maven.apache.org/guides/mini/guide-encryption.html>

To deploy the site from JGit HIPP (Hudson) at
<https://hudson.eclipse.org/jgit/> enable the Maven profile
**build-server** and add the Maven goals **site:site site:deploy**.

If you uploaded the site for a new release update the index
/home/data/httpd/download.eclipse.org/jgit/docs/latest/apidocs/index.html
to refer to the new release's site.

## EGit

The EGit project sources its documentation from the wiki and generates
Eclipse help content from it (under the covers, we are using [Mylyn
WikiText](https://wiki.eclipse.org/Mylyn/WikiText) to make this
possible). This significantly lowers the barrier for people to
contribute documentation to the EGit project. To contribute
documentation, simply modify the [EGit User's
Guide](https://wiki.eclipse.org/EGit/User_Guide). Have a look at the
[Style Guidelines](DocumentationGuidelines/StyleGuidelines "wikilink")
and [Eclipse Documentation Style
Guide](Eclipse_Doc_Style_Guide "wikilink") to get some guidance on how
to write good documentation. More on that can be found
[here](DocumentationGuidelines "wikilink").

The documentation is contained in the **org.eclipse.egit.doc** plug-in.
The **build-help.xml** drives the generation of the help content. It is
integrated into the maven build. The regular maven build of
**org.eclipse.egit.doc**

```bash
mvn clean install
```

will only package the help content committed to the egit repository. To
update the help content by downloading the latest documentation from the
wiki run

```bash
mvn clean install -Dupdate.egit.doc
```

Don't forget to check all the generated help pages and especially all
hyperlinks and images before pushing the updated help to the code review
system for inclusion into the continuous build.

The aim is to generate new documentation every month or so (or just on
demand). If you're making big changes or want the documentation
refreshed, please let us know on the egit-dev mailing list.

# Tests

## JGit Unit Tests

The JGit unit tests are executed during the maven build. To run them
from the Eclipse workbench use the launch configurations which are part
of the sources of the test bundles'.

## JGit HTTP Tests

The JGit HTTP tests in *org.eclipse.jgit.http.test* rely on the Jetty
web container.

To run these tests from Eclipse the Jetty feature is needed. Use one of
the target platforms as described in
[dependencies](#dependencies "wikilink").

## EGit Core Tests

The EGit Core tests are executed during the maven build for the bundle
*org.eclipse.egit.core.test*.

To run them from the Eclipse workbench use the launch configuration
which is part of the sources of the test bundle
*org.eclipse.egit.core.test*.

## EGit UI Tests

The EGit UI tests are using SWTBot, using the 'SWTBot for Eclipse
Testing' feature.

You need to install at least "SWTBot for Eclipse Testing" and "SWTBot
IDE Feature":

- <https://download.eclipse.org/technology/swtbot/snapshots/>

Starting a UI test from Eclipse:

- select the test class or test method
- click **Run As \> SWTBot Test**

![Image:Start-swtbot-test.png](images/Start-swtbot-test.png "Image:Start-swtbot-test.png")

Do not touch the mouse or keyboard when the UI test is running since
this may disturb the UI test by e.g. moving the current focus to another
window.

### During Maven Build

The tests are executed in the integration-test phase of the
[default Maven lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

If you want to skip execution of UI tests (only execute core tests):

```bash
mvn -P skip-ui-tests clean install
```

If you want to skip all tests:

```bash
mvn clean install -Dmaven.test.skip=true
```

## Auxilary testing tools

Any code, including testing code, does not always do what you expected
it to. The most common failure is probably the failure to actually
execute the part of the code you wanted to test. Code coverage tools
like [EclEmma](https://www.eclemma.org/) can easily visualize what part
of the code is being executed.

# Bugs

## Links

### Filing Bugs

#### How to file bugs

- [How to Report Bugs Effectively](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html)
  by Simon Tatham

#### File a bug

- [File a bug for EGit](https://github.com/eclipse-egit/egit/issues)
- [File a bug for JGit](https://github.com/eclipse-jgit/jgit/issues)

We moved issue tracking to GitHub. If a bug on <https://bugs.eclipse.org> is still relevant
for you then open a new bug on GitHub.

#### File a bug for a vulnerability

If you discovered a vulnerability you want to report send an email
to <security@eclipse-foundation.org> or file an issue
[here](https://gitlab.eclipse.org/security/vulnerability-reports/-/issues/new?issuable_template=new_vulnerability).
This will ensure that the discussion on the vulnerability is kept
private between the reporter and the committer group until the project
prepared a release fixing the vulnerability.

# Website

The EGit and JGit websites are located in Git repositories which are hosted on
[GerritHub](https://eclipse.gerrithub.io/admin/repos/q/filter:eclipse)

**EGit**

- File \> Import \> Git \> Projects from Git
- Select URL
  - HTTPS protocol:
        **<https://eclipse.gerrithub.io/eclipse-egit/egit-website>**
  - SSH protocol:
        **<ssh://user@eclipse.gerrithub.io:29418/eclipse-egit/egit-website>**
- in Repositories View on node "origin" click "Gerrit
    Configuration..." and select branch "master", then changes you push
    to upstream will end up in Gerrit for review and can be submitted
    there

**JGit**

- File \> Import \> Git \> Projects from Git
- Select URL
  - HTTP protocol:
        **<https://eclipse.gerrithub.io/eclipse-jgit/jgit-website>**
  - SSH protocol:
        **<ssh://user@eclipse.gerrithub.io:29418/eclipse-jgit/jgit-website>**
- in Repositories View on node "origin" click "Gerrit
    Configuration..." and select branch "master", then changes you push
    to upstream will end up in Gerrit for review and can be submitted
    there

# Contributing Patches

## Using Gerrit

EGit and JGit projects are using [Gerrit Code
Review](https://www.gerritcodereview.com/) for Git based patch
submission and review.

Both projects accept contributions *only* via Gerrit. Please do not send
patches by e-mail. Although both projects are mirrored to Github, EGit
and JGit also cannot accept Github pull requests.

***Migration from git.eclipse.org to eclipse.gerrithub.io***

Since the Eclipse Foundation decided to
[deprecate their Gerrit server](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/wikis/Gerrit/Gerrit-and-Bugzilla-deprecation-and-migration-plan)
EGit and JGit
[migrated their repositories to GerritHub](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3137)
at <https://eclipse.gerrithub.io>. The migration to GerritHub was
completed [on Nov 21, 2023](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3137#note_1391288).

GerritHub combines Gerrit for code review and GitHub for authentication,
issue tracking and browsing repositories.

- Find the Eclipse tenant of GerritHub here: <https://eclipse.gerrithub.io>

### User Account

- In order to contribute you need an [Eclipse user
  account](https://dev.eclipse.org/site_login/createaccount.php) on
  eclipse.org
  - On creation of a new account you must agree to the Contributor Agreement.
- For login to GerritHub and GitHub you need a [GitHub account](https://github.com/signup).
  - Associate your GitHub username with your Eclipse Account
    - Edit your [Eclipse account](https://accounts.eclipse.org/): login and click "Edit my account"
    - Set your GitHub username at the bottom of the page "Personal Information".
- If you are a project committer you will get an invitation to join
  the project's GitHub organization
  - Modifications of Eclipse user accounts are replicated every 2-3
    hours to GitHub, i.e. it could take a few hours to get this
    invitation
  - You can check in
    [GitHub settings](https://github.com/settings/organizations) if you are
    a member of the project's GitHub organization

### Login to GerritHub and OAuth access to GitHub

[GerritHub](https://eclipse.gerrithub.io) uses github.com for
authentication. Permissions are granted to GitHub teams which are
configured by Eclipse Foundation in the GitHub organisations
[eclipse-egit](https://github.com/eclipse-jgit) and
[eclipse-jgit](https://github.com/eclipse-jgit).

For that it needs an GitHub OAuth scope granting read access to
GerritHub:

**1. Login** to <https://eclipse.gerrithub.io> by clicking "GitHub Sign-in"

![Image:1-GerritHub-first-login.png](images/1-GerritHub-first-login.png "Image:1-GerritHub-first-login.png")

**2. On the first login GerritHub requests authorization for read access to GitHub**.

![Image:2-Gerrithub-Github-request-access.png](images/2-Gerrithub-Github-request-access.png)

- *Reviewer:* Review other people's changes using only your e-mail identity
- *Contributor:* Contribute and upload changes to JGit/EGit
- *ProjectCommitter:* Contribute to JGit/EGit as a committer
- *EclipseStaff:* Administrate Eclipse Foundation Projects, import new
  projects from GitHub to GerritHub

**If you are an EGit/JGit committer or Eclipse Foundation administrator**

- Request "organisation access" for the GitHub organisation
  eclipse-egit / eclipse-jgit.
- This request needs to be approved by an Eclipse Foundation
  administrator.
- It grants GerritHub read access to your membership in GitHub teams
  of the organisation used to check your committer / administrator
  status.

**All users need to click "Authorize gerritforge-ltd"** which want to

- participate in code review (contributors, committers)
- contribute changes (contributors, committers)
- administrate projects in eclipse.gerrithub.io (administrators)

The initial scope selection done at login is stored as a cookie.

You are redirected to <https://eclipse.gerrithub.io>

![Image:3-Redirect-to-Gerrithub.png](images/3-Redirect-to-Gerrithub.png "Image:3-Redirect-to-Gerrithub.png")

If you are a committer or administrator you can check if access to
github organisations was granted:

- Open <https://eclipse.gerrithub.io/settings/#Groups>
- If your request was approved you see groups of the GitHub
  organisation (e.g. "github/eclipse-jgit/technology-jgit-committers").

![Image:4-open-Gerrit-groups.png](images/4-open-Gerrit-groups.png "Image:4-open-Gerrit-groups.png")

- If the approval of your request takes too long open a ticket on the
  [Eclipse helpdesk](https://gitlab.eclipse.org/eclipsefdn/helpdesk).

**3. If you want to change your access scope**

- click "GitHub \> Scope"

![Image:5-Gerrithub-Github-Scope.png](images/5-Gerrithub-Github-Scope.png "Image:5-Gerrithub-Github-Scope.png")

- and select the access scope you want to use on GerritHub.

![Image:6-select-github-oauth-scope.png](images/6-select-github-oauth-scope.png "Image:6-select-github-oauth-scope.png")

**4. Click "login" to authenticate**.

![Image:7-login-to-github.png](images/7-login-to-github.png "Image:7-login-to-github.png")

- GitHub redirection after login may take up to 30 seconds to complete.
- Be patient, just wait and do not refresh the page until you are
  redirected to eclipse.gerrithub.io.

**Git over SSH**

When accessing GerritHub over SSH from git or EGit

- use your GitHub username
- upload your public SSH key to your GitHub account
  [here](https://github.com/settings/keys)
- Import the keys to GerritHub
  - Login to <https://eclipse.gerrithub.io> and click "GitHub \> Profile"
  - Select the keys you want and then press "Next".
- Gerrit SSH URL:
    [`ssh://username@eclipse.gerrithub.io:29418/eclipse-egit/egit`](ssh://username@eclipse.gerrithub.io:29418/eclipse-egit/egit)
- Find all the repositories
    [here](https://eclipse.gerrithub.io/admin/repos/q/filter:eclipse)

**Git over HTTPS**

When accessing GerritHub over HTTPS from git or EGit

- use your GitHub username and the Gerrit HTTP password which can be
  generated
  [here](https://eclipse.gerrithub.io/settings/#HTTPCredentials)
- Gerrit HTTPS URL:
  [`https://`](https://)<username>`@eclipse.gerrithub.io/a/eclipse-egit/egit`
- Find all the repositories
  [here](https://eclipse.gerrithub.io/admin/repos/q/filter:eclipse)

### SSH Keys

- Add one or more public SSH keys to [your GitHub account here](https://github.com/settings/keys).
- If you do not have keys already, you must create a public and
  private pair of SSH keys. It is strongly recommended that you
  [use a passphrase](https://help.github.com/working-with-key-passphrases).
- Generating SSH key pair on command line

  ```bash
  ssh-keygen -t ed25519 -C "your_email@youremail.com"
  ```

- Execute SSH once to accept the host key

  ```bash
  ssh -p 29418 username@eclipse.gerrithub.io
  ```

- [Generating SSH key pair in Eclipse](https://wiki.eclipse.org/EGit/User_Guide#Eclipse_SSH_Configuration)

### Legal Paperwork

Before your first contribution can be accepted, you need to
electronically sign the
[Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php)(ECA).
The ECA is good for three years. Find more information in the
[ECA FAQ](https://www.eclipse.org/legal/ecafaq.php).

Minimally, all Git commits you contribute must have the following:

- A single line summary in the comment field, followed by a more
  detailed descriptive paragraph;
- Your credentials (email address) captured in the "Author" field
- In addition ensure that the contributed code is licensed under the
  project license (EPL 2.0 for EGit and EDL 1.0 for JGit). This is
  done by putting a
  [copyright and license header](https://www.eclipse.org/projects/handbook/#ip-copyright-headers)
  into every new java file. See other existing project source files
  for the correct content.

With a valid ECA on file and the copyright and license header in place,
we will be able to accept small patches (\<1000 LoC) immediately. For
larger patches, we will also have to create a contribution questionnaire
for review by the Eclipse IP team, but this usually doesn't require
additional actions from you.

To verify whether a contribution
[requires a CQ](https://dev.eclipse.org/mhonarc/lists/eclipse.org-committers/msg00973.html),
use one of the following git commands to check:

- If it's committed: `git log --shortstat`
- If not committed: `git diff --stat`

These commands tell you the number of insertions(+), and deletions(-).
If the total number of lines inserted (e.g. added) in a contribution is
greater than 1000 (yes, this includes comments) then a CQ is required.

### Doing Code Reviews with Gerrit

- Visit the [Eclipse tenant of GerritHub](https://eclipse.gerrithub.io) to start reviewing,
- [Register to watch projects](https://eclipse.gerrithub.io/settings/#Notifications) if
  you want to be notified by email on new or updated changes pushed
  for review
- Adjust your [Gerrit settings](https://eclipse.gerrithub.io/settings/) to
  customize it to your needs
- See the [Gerrit user guide](https://eclipse.gerrithub.io/Documentation/intro-user.html)
  for more information about using Gerrit.
- The [EGit tutorial](User-Guide#EGit_Tutorial_.28EclipseCon_Europe_Nov_2011.29)
  walks you through the basic steps of working with Gerrit and EGit.
- Use [Gerrit queries](https://eclipse.gerrithub.io/Documentation/user-search.html)
  to filter the review list for changes you are interested in:
  - [EGit changes pending in review](https://eclipse.gerrithub.io/q/project:eclipse-jgit/jgit+status:open)
  - [JGit changes pending in review](https://eclipse.gerrithub.io/q/project:eclipse-egit/egit+status:open)

### Using Gerrit with git command line

- Upload your patch from Git to the target project:

  ```bash
  git push origin HEAD:refs/for/master
  ```

- Visit the [GerritHub](https://eclipse.gerrithub.io/) to start reviewing

### Using Gerrit with EGit

Eclipse will look for your private key in the SSH2 Home location
specified in the General\>Network Connections\>SSH2 Preference Page.

- [Clone the JGit and EGit repositories](User-Guide#Cloning-Remote-Repositories)
  and select **Gerrit Configuration...** in the context menu of the
  remote "origin" in the Git Repositories view to
  [configure pushing to the code review queue](User-Guide#Gerrit-Configuration).
- Visit our [GerritHub](https://eclipse.gerrithub.io/) to start reviewing

## Granularity of Changes

- **Make small commits**, as small as reasonable. This makes them easy to review.
- Each commit should have a commit message that explains very clearly
  what the commit sets out to achieve (unless this is abundantly clear
  from the code itself, which is basically only the case for trivial
  patches).
- When you fix a bug then report which bug you fix.
- When there are deeper reasons for doing things the way the commit
  does, then explain these as well. This all is for the reviewers and
  yourself: the context of the commit is completely clear.
- **Do not mix concerns in commits** but have a commit do a single thing.
  This makes them reviewable 'in isolation'. The purpose of the commit
  is clear and can be understood easily by the reviewers and yourself.
- **Do not break the build and tests** for **any commit**: this is very
  important for bug hunting.
- Split your work into multiple smaller pieces of work (when possible)
  and implement each of these pieces in a series of commits.
- A series of commits should work towards a 'feature' in a clear way
  and only 'enable' the feature in the last commit of the series.
- In a series of commits first lay the groundwork and then build on
  that towards the feature.

### Branches

When working with Gerrit, you can create local branches as you wish.
When you are ready to push your changes, only the commits from your
branch are pushed and are converted to reviews on Gerrit. The branch
name itself is not visible on Gerrit.

Do not mix unrelated changes in local branches: When you encounter a bug while
working on something then create a new branch to fix the bug. Make sure
you base it on the state of the remote branch that you want your fix to
go to, e.g. *origin/master*. If you have other changes that depend on
the bug being fixed then rebase your work on that new branch.

Merge/Rebase: If you want your branch to include new commits from the
remote repository, rebase your local branch. The reason for this is that
in Gerrit, changes are reviewed one commit at a time, and modified until
all review feedback has been addressed. This is different from a pull
request workflow, where the combined changes are reviewed and feedback
is addressed with additional commits.

## Coding standards

Eclipse has standards for how to write code.

- [Coding conventions](https://wiki.eclipse.org/Coding_Conventions)
- [User interface guidelines](https://eclipse-platform.github.io/ui-best-practices/)

These documents have links to other document. Browse through them
without expecting to learn everything, just so you know roughly what
areas and types of details they covert. When you are not sure about how
to write a piece of code or design the user interface, these are the two
first places to look at.

In addition there is all the worlds collective knowledge on how to write
programs that shine. When there is a conflict, the Eclipse guide lines
and conventions take precedence.

Breaking the rules is ok if there is a very good reason and you can tell
us what that reason is.

In addition to these general rules, we regard performance high. If the
EGit plugin is slow in any way, that is a bug and should be reported and
fixed. Java isn't slow, but there is a lot of slow Java code.

### Braces for one-line statements

Before 3.7.0 both in JGit and EGit, the preferred coding style was to
leave off braces around statements with one line (with some exceptions
to this rule), e.g.:

```java
if (condition)
    doSomething();
```

Starting with 3.7.0 braces are mandatory independently on the number of
lines, without exceptions. The old code will remain as is, but the new
changes should use the style below:

```java
if (condition) {
    doSomething();
}
```

The main reason to the change was to simplify the review process, coding
guidelines and to make them more consistent with Eclipse code formatter,
see .

### Removing trailing whitespace

In JGit and EGit we have enabled the save action "Remove trailing white
spaces on all lines" for Java sources. This works except for empty
comment lines, see .

As a workaround, use the following sequence of commands in the Java
editor to trick the save action:

- remove the offending trailing whitespace
- the save action re-adds the trailing whitespace
- CTRL-Z (CMD-Z on Mac) removes the re-added whitespace without
  triggering the save action again

Another workaround is to use
[this little script](https://stackoverflow.com/questions/10413922/convert-spaces-to-tabs-in-lines-i-changed-in-a-commit?answertab=active#tab-top)
from the command line to edit away trailing whitespace from changed lines.

### Use of the "final" modifier

New code uses the "final" modifier in the following
circumstances[1](https://gerrit-review.googlesource.com/c/gerrit/+/61701/).

*Always*:

- final fields: marking fields as final forces them to be initialized
  in the constructor or at declaration
- final static fields: clearly communicates the intent
- where necessary to use final variables in inner anonymous classes
- for simple local constants, e.g. final int MAX_RETRIES = 5;

*Optional*:

- final classes: use when appropriate, e.g. API restriction
- final methods: similar to final classes

*Never*:

- local variables: it clutters the code, and makes the code less
  readable. When copying old code to new location, finals should be
  removed
- method parameters: similar to local variables

### Null type annotations

We use
[Eclipse JDT null check analysis](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Ftasks%2Ftask-using_null_type_annotations.htm)
with null annotations in package `org.eclipse.jgit.annotations` in method signatures
to help avoiding NullPointerExceptions.

## Commit message guidelines

- The **commit message subject** should fit on one line, try to keep it
  shorter than 50 characters, at most 72. A blank line separates it
  from the body of the message.
- The commit message subject should be a clear and concise description of the
  change. It is recommended to start with the modified subsystem,
  followed by a colon and a description starting with capital letter
  and without period at the end. For example:
  `UploadPack: Use reachability checker to validate non-advertised wants`
- In case of release engineering tasks without bugzilla entries the
  commit message header may look like "\[findbugs\] Fix warning XYZ
  for String constructor". The prefix in brackets is an indication why
  this comes without a corresponding bug.
- The **commit message body** follows after a newline providing a more
  detailed description of the change.
- Format the commit message to have newline characters after every
  60-70 characters.
- Find more reasoning about commit message formatting in
  ["A Note About Git Commit Messages"](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- **Commit message trailers** (everything following the last blank line
  in the commit message) in *Key: value* format are used for
  additional commit meta data. Some tools especially *Gerrit* parse
  this meta data to provide additional functionality. You can use the
  [git interpret-trailers](https://git-scm.com/docs/git-interpret-trailers)
  command to add or parse trailer lines at the end of commit messages.
  - If there is an associated bug number in GitHub about it, it
    should be linked as a *Bug: jgit-1234* or *Bug: egit-134* trailer
    right before Gerrit's *Change-Id* trailer (if available) or
    towards the end. Use exactly the capitalization "Bug", since the
    automatic linking mechanism to the bug database is case sensitive.
  - A *Gerrit Change-Id* trailer is required for all changes pushed
    to Gerrit (to enable pushing new patchsets for the same change),
    it should be added in the format shown below. Use the
    [Gerrit commit message hook or EGit](EGit/Contributor_Guide#Install_the_commit-msg_hook_in_your_repository)
    to add the *Change-Id*.
  - A *Signed-off-by* can be added at the end of the commit message
    (see example below). It may be used to list all who modified
    (amended, rebased, cherry-picked) this change. This trailer
    [isn't mandatory anymore](https://www.eclipse.org/lists/eclipse.org-committers/msg01291.html).

```git
CommitDialog: Fix the commit dialog to respect the workbench's selection

Originally, the commit dialog would automatically check off all
files in the dialog. This behaviour contradicts a user's expectation
because their selection in the workbench is completely ignored. The
code has been corrected to only preselect what the user has actually
selected.

Bug: egit-12345
Change-Id: I71ac4844ab9d2f848352eba9252090c586b4146a
Signed-off-by: Your Name <your.email@example.org>
```

## License Header

All new code files, including test code, must have a license header.

**JGit** is licensed under the
[Eclipse Distribution License](https://www.eclipse.org/org/documents/edl-v10.php)
which is a form of the [BSD-3-Clause License](https://opensource.org/licenses/BSD-3-Clause).
Use of this license was approved in a
[meeting of the board in Sep 2009](https://www.eclipse.org/org/foundation/boardminutes/2009_09_16_Minutes.php).

The license and copyright header to be used for **JGit** is

```java
/*
 * Copyright (c) YEAR CONTRIBUTOR[ and others]
 * 
 * This program and the accompanying materials are made available under the
 * terms of the Eclipse Distribution License v. 1.0 which is available at
 * https://www.eclipse.org/org/documents/edl-v10.php.
 *
 * SPDX-License-Identifier: BSD-3-Clause
 */
```

**EGit** is licensed under the
[Eclipse Public License 2.0](https://www.eclipse.org/legal/epl-2.0/) and uses the license header

```java
/*******************************************************************************
 * Copyright (c) YEAR CONTRIBUTOR[ and others.]
 *
 * All rights reserved. This program and the accompanying materials
 * are made available under the terms of the Eclipse Public License 2.0
 * which accompanies this distribution, and is available at
 * https://www.eclipse.org/legal/epl-2.0/
 *
 * SPDX-License-Identifier: EPL-2.0`
 *******************************************************************************/
```

The license header is placed at the very beginning of a file; in Java
files above the "package" line.

See <https://www.eclipse.org/legal/copyrightandlicensenotice.php> for
more information.

## Copyright

Copyright statements take the form

```java
Copyright (c) {year} {owner}.
```

The {year} is the year in which the content was created (e.g. “2004”).

The {owner} is the name of the copyright holder. If the content is subsequently
modified and appended to by other copyright owners, the words "and others" are
typically appended. So for example: "XYZ Corp." or "XYZ Corp. and others". The
words "and others" are used to avoid having to list every copyright owner and
because often, most of the content in the file was contributed by the initial
copyright owner with subsequent modifications by others being smaller.
However, especially if the number of copyright owners is small (e.g. two),
they may all be listed in a single copyright statement (for example: 
"XYZ Corp., John Smith, and ABC Enterprises."). Alternatively, additional
copyright holders may be added by including multiple copyright statements.

For more details see the
[Eclipse Project Handbook](https://www.eclipse.org/projects/handbook/#ip-copyright-headers).

## Test before submitting

- Add automated tests for enhancements and bug fixes to ensure
  functional correctness and avoid regressions
- Run all existing tests. It does not take very long.
- Pay attention to the Java and Eclipse SDK baselines. EGit requires
  only Java 11 and Eclipse 4.26. You cannot use API's that are newer.

# Gerrit Code Review Cheatsheet

## Install the commit-msg hook in your repository

```bash
scp -p -P 29418 username@eclipse.gerrithub.io:hooks/commit-msg .git/hooks/
```

This will ask for a password. It is the password that you have to
generate in the *SSH Keys* section of settings in your Gerrit account.

You can alternatively [download the file](https://eclipse.gerrithub.io/tools/hooks/commit-msg).
The [hook](https://gerrit-review.googlesource.com/Documentation/cmd-hook-commit-msg.html)
helps append a Change-Id trailer to your commit message.

EGit can also generate a Gerrit Change-Id into your commit message both
[manually](EGit/User_Guide#Commit_Message) or in an
[automated](EGit/User_Guide#Gerrit_Configuration) way.

## To create a new change

```bash
git push origin HEAD:refs/for/master
```

## To update an existing change with a new commit

Amend the commit you want to improve and push it for review again

```bash
git commit --amend
git push origin HEAD:refs/for/master
```

This works because Gerrit links the new commit to the prior change based
upon the Change-Id footer in the commit message. (This is automatically
generated by the commit-msg hook you installed above.) If you refuse to
use the commit-msg hook, or don't have a Change-Id footer, you should
read the Gerrit documentation on
[change-id trailers](https://eclipse.gerrithub.io/Documentation/user-changeid.html)
and
[replacing changes](https://eclipse.gerrithub.io/Documentation/user-upload.html#push_replace).

**Note:** To be picked up by Gerrit, a *Change-Id* trailer must be in the
bottom portion (last paragraph) of a commit message, and may be mixed
together with the *Signed-off-by*, *Acked-by*, or other such trailers.
If your *Change-Id* trailer is ignored it's probably not in the last paragraph.

## To compare bulk diffs using Git

Since each Gerrit review patchset actually commits its own tree, you can
pull out the trees and compare them.

If you've got a large changeset, and you want to be able to do diffs
between them via (command line) git instead of browsing on the web, then
you can fetch the individual changes and then perform a diff. For example,
[<https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/2>](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/2)
shows the 'download' section for each patchset. In this case, it looks
like:

- Patch Set 1
    `git pull origin refs/changes/02/2/1 (1d3331a91bd477d3f70cde9613576cf9688ac358)`
- Patch Set 2
    `git pull origin refs/changes/02/2/2 (13ab9a43d4d512963556a92e889b1204d32f8e68)`
- Patch Set 3
    `git pull origin refs/changes/02/2/3 (d14cc645655683ba3e30a35833fb2282142e898f)`
- Patch Set 4
    `git pull origin refs/changes/02/2/4 (43de8d385b614c72fd796e17da75d381f6e0cc25)`

Performing a `git pull` will both get the bits and merge them into your
tree, which won't do what you want for comparison. So, in order to get
the bits (but not merge), you need to do a `git fetch` instead. Let's
say we want to diff the last two patches against each other rather than
reviewing the entire patchset again:

```bash
git fetch origin refs/changes/02/2/3
git fetch origin refs/changes/02/2/4
git diff d14cc645655683ba3e30a35833fb2282142e898f 43de8d385b614c72fd796e17da75d381f6e0cc25
# or 
git diff d14cc6 43de8d
```

Git fetched data will stay around in your repository, but will be
'orphaned' if no references point to it. To clean up, you can run
`git gc` or wait until this happens automatically.

## Trigger Jenkins build for a change

We have build jobs **jgit.gerrit** on <https://ci.eclipse.org/jgit/>,
and **egit.gerrit** and **egit-github.gerrit** on
<https://ci.eclipse.org/egit/> which are triggered automatically when a
new change or a new patchset for an existing change is pushed for
review. These jobs will comment on the respective change when the build
is started and when it's finished and vote on the change according to
the build and test results.

Sometimes you may want to retrigger such a build e.g. because it may
have failed due to some temporary problem. Committers can manually
trigger these jobs in the following way:

- Go to [Trigger a Gerrit event manually](https://ci.eclipse.org/jgit/gerrit_manual_trigger/) page
- Search for a change you'd like to build
- Select the patch set(s) you want to trigger
- Press **Trigger Selected** button

If you are not a committer and need to retrigger a build ask for that on
the mailing list.

## To approve a change

- Click "Reply"
- Vote on the Submit Requirements

## To add a reviewer

Once you've pushed your commit to Gerrit for review, you can go to the
web page (<https://eclipse.gerrithub.io>) and see your changes. By
clicking on the review, there's an option to add a reviewer by e-mail
address; they'll then be sent a message indicating that they'd like your
review on the item.

It's usually not necessary to add any reviewers, it should be reviewed
by the committers sooner or later. If this hasn't happened, you can look
for people that did changes in the same area and add them as reviewers.
It's also ok to comment on a change to "bump" its visibility.

## Code Review

The code review category indicates your opinion on the quality of the
code, and how well it fits within the purpose of the existing
surrounding code. A +2 vote from any committer is required before
submission can occur. A -2 vote from any committer will block
submission.

## Submission Guidelines

We strive to use Gerrit to improve our understanding of the code base
and improve quality.

In order to ensure a proper review happens, some simple guidelines
should be followed:

- vote 0/-1 for not-ready-to-submit (AKA WIP) own proposals, +1 otherwise;
- If a changeset is not-ready-to-submit, please put [RFC] or
  [DRAFT] in the message to let people know
- let non-trivial changes be in review for at least 24 hours
- if you want your changeset reviewed by someone, please add them as a
  reviewer

# Tips & Tricks

## Class Loading Issues

If you encounter strange class loading issues during runtime (e.g. on UI
test executions) the following might help:

Enable tracing in your launch configuration to get information how
imported packages are resolved at runtime. Select the Tracing tab in
your launch configuration, select *Enable tracing*, select plug-in
*org.eclipse.osgi*, select category *resolver/wiring* on the right side.
