# How to Contribute

Netatalk source code is hosted in a shared git repository.

This section describes the general workflow and lifecycle of code
contributions in the Netatalk Project, and how to get new code accepted
into release branches. It is applicable to Netatalk Team members and
external contributors alike. Please read this thoroughly and familiarize
yourself with the process before submitting code to the project.

## Git Installation

If you haven't used git before, you should probably familiarize yourself
with the [Git
tutorial](http://www.kernel.org/pub/software/scm/git/docs/gittutorial.html).

The examples in the following sections are based off of the tools and
syntax used by git v1.5.3 or later. Either apt-get, yum, or make install
the tools. See [Git
documentation](http://www.kernel.org/pub/software/scm/git/) for more
details on this part.

## Branching model

- The `main` branch is where development of new features is taking place.
- Branches named `branch-netatalk-x-y` are for stable releases.
- Make your code changes in a feature branch, and submit a Pull Request against the target branch.
- Before submitting PRs against stable branches, please make sure an issue report has been filed first.
- When patching stable branches, prioritize submitting PRs for those stable branches. The patches can be cherry-picked to `main` by a maintainer later.
- The issue report must be referenced in the commit message.
- We allow rebase merges only; no branch merges.

## Review process

We require formal review of all patches with more than trivial code
changes.

The author of patch should add a signed-off tag and the reviewer adds a
reviewed-by tag. Very formal, but it encourages better coding and
documentation.

This means every commit in main should have been reviewed by two team
members (if the author is a team member, only one review by another team
member needed).
This rule is suspended when the project has only one active team member.

This is inspired by the process used in the
[Samba](https://wiki.samba.org/index.php/CodeReview) project.

## Commit messages

Commit messages should have a short, descriptive first summary line that
begins with the affected component, and ends with the GitHub issue
ticket # e.g.

> afpd: new options "force user" and "force group", GitHub #1234

This is helpful when browsing a git log in oneline mode.

Then the commit message should explain what the change is about, the
more, the better.

At the end the author adds their signed-off tag.

## Basic Netatalk Git

The mother git repository is located at
`https://github.com/Netatalk/netatalk.git`

If you are a Netatalk team member, you create and push work branches
directly in the mother repository.

If you are an non-member code contributor (thank you for volunteering!)
then work from your own fork of the Netatalk repository. Please follow
the [GitHub workflow to create your
fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo),
and then clone that fork in the steps below.

Step Zero is to set your name and email address for commits:

```
$ git config --global user.email Your.Email@domain.com
$ git config --global user.name "Your Real Name"
```

Next, clone the repository:

```
$ git clone https://github.com/Netatalk/netatalk.git 
Initialized empty Git repository in /home/frank/test/.git/
remote: Counting objects: 31503, done.
remote: Compressing objects: 100% (11427/11427), done.
remote: Total 31503 (delta 24830), reused 25450 (delta 19869)
Receiving objects: 100% (31503/31503), 6.52 MiB | 2.38 MiB/s, done.
Resolving deltas: 100% (24830/24830), done.
$ cd netatalk
```

List local and remote branches:

```
$ git branch
  * main

$ git branch -r
origin/branch-netatalk-2-0
origin/branch-netatalk-2-1
origin/branch-netatalk-2-2
origin/branch-netatalk-3-0
origin/branch-netatalk-3-1
origin/main
```

Creating your own working branch from main:

```
$ git checkout main
$ git checkout -b my_branch
Branch my_branch set up to track remote branch refs/remotes/origin/develop.
Switched to a new branch "my_branch"
```

Do your own local work:

```
$ mkdir git-test
$ echo "hello" > git-test/README
```

View status of changes

```
$ git status
# On branch my_branch
# Untracked files:
#   (use "git add `<file>`..." to include in what will be committed)
# 
#       git-test/
nothing added to commit but untracked files present (use "git add" to track)
```

Add our new file to the local branch index:

```
$ git add git-test
$ git status
# On branch my_branch
# Changes to be committed:
#   (use "git reset HEAD `<file>`..." to unstage)
#
#       new file:   git-test/README
#
```

Commit changes:

```
$ git commit -m "Example file for HOWTO"
Created commit ad9a1eb: Example file for HOWTO
 1 files changed, 1 insertions(+), 0 deletions(-)
 create mode 100644 git-test/README
```

Do some more work and commit local changes...

Now fetch the remote branch history: 

```
$ git fetch
```

To present your patchset properly to other developers, please rebase
your patches against the branch you are developing against: 

```
$ git rebase origin/main
```

Obviously, replace "origin/main" by whatever branch you are
developing against. If you have created a mess in your local patch
queue, "git rebase -i" might help you out.

### .gitignore

The policy in this project is to define .gitignore patterns only for files
and directories that are generated by the netatalk build system.
So for instance, the macOS .DS_Store metadata file, or IDE settings files,
should *not* be filtered out in the netatalk .gitignore file.
If a developer wants to filter out environment specific files,
we recommend creating a [global .gitignore](https://sebastiandedeyne.com/setting-up-a-global-gitignore-file/)
file for your particular setup.

## Pull Requests

All new code must go through the GitHub Pull Request workflow, which
involves at least one project member doing code review and signing off
on it, before merging to the target branch.

The description of the workflow can be read in [GitHub
documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
and will not be repeated here.

The title of the PR should be descriptive and fit on one line. It should _not_ contain the GitHub ticket number.
When it is a PR against a _stable branch_, prepend a tag with the major and minor Netatalk version.
For PRs against the **main** development branch, do not prepend any tags.

A good example:

> [3.2] meson: Allow choosing shared or static libraries to build

In the PR summary, make sure you add a description of the purpose of the PR,
with a breakdown of the major changes that it is making.

The PR reviewers will be automatically assigned based on the CODEOWNERS settings,
so sit back and relax while a project member follows up!

## Build system

In the stable netatalk release 3.2.0 (and 2.4.0) we introduced the [Meson build system](https://mesonbuild.com/), initially in addition to the traditional GNU autotools build system. As of version 4.0.0, autotools macros were completely removed, and Meson is now the only build system option.

Meson is faster at building the netatalk source code by an order of magnitude. Additionally, it allows us in the development team to work more effectively to fix bugs and add functionality. And finally, it removes the need to "bootstrap" the build system which introduces thousands of lines of boilerplate macros.

See the [INSTALL](https://github.com/Netatalk/netatalk/blob/main/INSTALL.md) file in the netatalk code tree for more details on how to use the Meson build system.

# Copyright and license

The Netatalk project as a whole is distributed under the GNU GPL v2.
Code covered by other, compatible, FLOSS licenses are also included in the package.

It is strongly recommended that new code contributed to this project is also licensed under the GNU GPL v2 license.
This is an example copyright header that you can put in the top of new source files, formatted as a C code comment.

```
/*
 * Copyright (C) Firstname Lastname 20XX
 * All Rights Reserved.  See COPYING.
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2 of the License, or
 * (at your option) any later version.
 */
```

For other languages, use the appropriate code comment syntax.

# Coding Standards

The baseline C language standard revision for the netatalk codebase is C11.

Note that since the netatalk code was originally written in the late 80s and early 90s, there are still parts of the codebase that is archaic.
Contributors are welcome and encouraged to modernize the code and use recent C language conveniences compliant with C11.

The use of memory safe standard library BSD-isms such as `strnlen()`, `strlcpy()`, and `strlcat()` is also encouraged.
In fact, `include/atalkd/compat.h` contains wrappers for these three functions for standard C libraries that don't support them natively.

## C static analysis

Certain coding conventions and best practices are enforced through static analysis provided by SonarQube, running in GitHub CI.

This project uses a [custom Quality Profile](https://sonarcloud.io/organizations/netatalk/quality_profiles/show?name=Netatalk+way&language=c),
so you can refer to this for the current list of active static analysis rules.

New code is expected to introduce no new Security or Reliability bugs, while keeping new Maintainability bugs to a minimum.
Project members will get immediate feedback by the CI workflow, while external contributors' code will only get scanned after being merged.

## C code style

This project has adopted a C coding style guide applied across the entire codebase.
The intended outcome is to make the code more readable, and to make collaboration and maintenance easier.
With automated enforcement of the style guide, the manual overhead of fiddling with layout is eliminated.

### Automatic formatting

The style guide is automatically enforced with [astyle](https://gitlab.com/saalen/astyle) v3.6.x and an `.astylerc` options file.
Before submitting new code, run `astyle --project --recursive '*.h' '*.c'` in the root of the netatalk source tree.
You can also use the `./contrib/scripts/codefmt.sh` convenience script to the same effect.

**NOTE:** There are known bugs in the astyle 3.6 release series that cause a marginal amount of unwanted formatting in our codebase.
To work around this, we exclude a handful of files from formatting in `.astylerc`.

- [#26](https://gitlab.com/saalen/astyle/-/issues/26): incorrect switch statement indentation when function return a struct
- [#77](https://gitlab.com/saalen/astyle/-/issues/77): pointer operator treated as multiply operator after type casting

### Rules

- General rules
  - Four space indentation
  - Max 80 char line lengths
  - Variable and function names should be in snake_case
  - Lists of symbols, files etc. should be sorted in alphabetic order, unless a constraint dictates otherwise
  - One variable declaration and definition per line
  - Code documentation comments should be in kernel-doc format
  - Alphanumeric symbols in optarg should be in alphabetical order, with unary options first and parameter options second

Ex.

```
getopt(ac, av, "flsA:D:m:r:")
```

- Headers
  - Cluster headers in this order: First system libraries, second 3rd party libraries, third libatalk headers, fourth local headers
  - Within each cluster: Sort header include directives in alphabetical order, unless a particular sequence is required

- Braces
  - Starting braces are broken from function definitions, but attached for all other block types
  - When on the same line, one space padding between condition and starting brace
  - Always use braces on single-line blocks

Ex.

```
int return_zero(int i)
{
    if (i == 0) {
        return 0;
    }
}
```

- Code comments
  - C style comments, not C++ style
  - Comments should come on the line before the code it describes; avoid trailing comments on the same line
  - Single line: `/* Your comment goes here */`
  - Multi line comments use a `*` prefix

Ex.

```
/*
 * Your comment goes here
 */
```

- Padding and alignment
  - Pointer and reference operators (*, &, or ^) should be aligned to the variable name
  - One space padding after comma
  - One space padding after paren headers ('if', 'for', etc.)
  - One space padding before and after operators ('+', '-', etc.)
  - No padding for unary operators ('i++')
  - No padding inside parentheses or brackets ('if (1 == 0)')

- Empty lines and trailing spaces
  - No trailing spaces
  - Max one empty line in sequence
  - Empty line padding before and after unrelated blocks, labels, etc.

## Meson code style

We use [Muon](https://github.com/annacrombie/muon)'s opinionated formatter - `muon fmt` -
to format all the meson.build files as it applies the meson syntax recommendations to all files.

Install muon and save the following script as 'muonfmt' in your local bin directory (chmod +x it too):

```
#!/bin/bash

find . -type f -name "meson.build" -exec muon fmt -i {} \;
```

Then all you need to do is:

```
cd netatalk
muonfmt
```

You can also use the `./contrib/scripts/codefmt.sh` convenience script to the same effect.

*Note:* In Debian and derived distros, the muon package and binary are called `muon-meson`.

## Perl code style

Perl code distributed with netatalk should follow the common style guide, enforced by `perltidy` and the `.perltidyrc` config file.

For example, it should use four space indentation with a max 120 char line length.

Brace, square bracket, and parentheses tightness should be max, meaning no inner space padding. The exception is block braces, which should have a one space padding.

Opening braces should always be trailing at the right of the condition or method definition, with a cuddled else statement.

## Shell script code style

First off, we expect all shell scripts distributed with netatalk to be POSIX compliant and run in the `sh` interpreter.

As with the other code styles, we expect four space indentation, including for switch statements.

We also like to see a one space padding between all operators.

The coding style is enforced through an `.editorconfig` file in the repo root, together with the `shfmt` beautifier.

# Links to Developer Resources

-   [AFP Programming
    Guide](https://developer.apple.com/library/mac/#documentation/Networking/Conceptual/AFP/Introduction/Introduction.html)
-   [AFP Reference
    Guide](https://web.archive.org/web/20130906023421/https://developer.apple.com/library/mac/documentation/Networking/Reference/AFP_Reference/Reference/reference.html)
-   [Inside Macintosh: Macintosh Toolbox Essentials Chapter 7 - Finder
    Interface](http://developer.apple.com/legacy/mac/library/documentation/mac/toolbox/Toolbox-463.html)
-   [Inside AppleTalk: AppleTalk Filing Protocol v1.1](https://archive.org/details/inside-appletalk/page/n201/mode/2up)
-   [Finder Interface
    Reference](https://web.archive.org/web/20100317155553/http://developer.apple.com/legacy/mac/library/documentation/Carbon/Reference/Finder_Interface/Reference/reference.html)
-   [Technical Note TN1150 HFS Plus Volume
    Format](http://developer.apple.com/mac/library/technotes/tn/tn1150.html#FinderInfo)
-   [CarbonHeaders
    source](https://web.archive.org/web/20130929082911/http://www.opensource.apple.com/source/CarbonHeaders/CarbonHeaders-9A581/Finder.h)
-   [Mac OS X 10.6.2
    source](http://www.opensource.apple.com/source/xnu/xnu-1486.2.11/bsd/vfs/vfs_xattr.c)
-   [AppleSingle and AppleDouble v1 format
    internals](https://web.archive.org/web/20120721220757/http://users.phg-online.de/tk/netatalk/doc/Apple/v1/)
-   [AppleSingle/AppleDouble Formats for Foreign Files Developer's Note
    (version2)](https://archive.org/details/AppleSingle_AppleDouble)
-   [AppleShare: Platforms and Mac OS Releases Supported](https://web.archive.org/web/20160327000117/https://support.apple.com/kb/TA21622?locale=en_US)
-   [AppleShare and AppleShare IP File Sharing: Chart of All Limitations](https://web.archive.org/web/20150402101950/https://support.apple.com/kb/TA21611?locale=en_US)
-   [AFP Version Differences](https://developer.apple.com/library/archive/documentation/Networking/Conceptual/AFP/AFPVersionDifferences/AFPVersionDifferences.html#//apple_ref/doc/uid/TP40000854-CH230-SW1)
