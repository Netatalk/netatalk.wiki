# Release Process for Maintainers

Process for preparing and publishing Netatalk releases. The intended audience for this document is Netatalk project maintainers.

## Making a stable release

-   Update `CONTRIBUTORS.md` if any new code contributors have emerged

-   Update `NEWS.md` and commit the changes.

-   Bump version number by editing `meson.build` and update the "version" line near the top. Commit the changes.

-   Configure netatalk with manual, tests, and localization (requires `po4a`, `cmark-gfm` or `pandoc`, and `perl` with the YAML::PP library, e.g. `libyaml-pp-perl` on Debian or `perl-YAML-PP` on Fedora)

```
meson setup build -Dwith-appletalk=true -Dwith-website=true -Dwith-docs-l10n=true -Dwith-manual-install-path=/path/to/netatalk.io/manual
```

-   Commit the refreshed `COMPILATION.md` file in the root

-   Update the localization po files to resolve fuzzy strings and translate new ones

-   Merge and install the localization(s)

```
sudo meson install -C build
```

-   Go to the netatalk.io code repo and commit the updated documentation

***Note*** For 3.x and 2.x branches, also update the version string in `VERSION`.

-   Configure netatalk with manual and tests (requires `cmark-gfm` or `pandoc`, and `perl` with the YAML::PP library, e.g. `libyaml-pp-perl` on Debian or `perl-YAML-PP` on Fedora)

```
meson setup build -Dwith-appletalk=true -Dwith-testsuite=true
```

- Compile and install netatalk (the latter will put the updated documentation in the specified netatalk.io code repo)

```
meson compile -C build
meson install -C build
```

-   Run the distribution script, and fix any errors

```
meson dist -C build
```

-   Once the distribution builds cleanly, tag the release.
-   Requires a PGP public key to be registered with GitHub in order to sign the tag and tarball.

```
git tag -s netatalk-3-2-0
git push origin netatalk-3-2-0
```

-   Sign the release tarball

```
gpg --armor --detach-sign -u KEYFINGERPRINT netatalk-4.3.1.tar.xz
```

-   Create the Webmin Module release tarball

```
meson setup build -Dwith-webmin=true -Dwith-init-hooks=false -Dwith-init-style=systemd -Dwith-install-hooks=false --sbindir=/usr/sbin --sysconfdir=/usr/etc --reconfigure
meson compile -C build
meson install -C build --tags webmin
```

-   Reset version to the "dev" version of the next planned release, e.g. `3.1.19dev`, and commit the changes

-   In the GitHub web interface, draft a new release. Choose the tag
    that you just pushed to the remote. Name the release and generate
    the release notes. Write a summary of the release, and touch up the changelog if needed.
    **(This step is automated in the Release workflow)**

-   Upload the xz compressed tarball, checksum file(s), asc signature, and the Webmin Module tarball

-   In the [netatalk.io](https://github.com/Netatalk/netatalk.io) repository, author the news story and other version bumps, commit and push.

-   Synchronize branches and tags with the [netatalk GitLab mirror](https://gitlab.com/netatalk-team/netatalk)

-   Go to [SourceForge Files](https://sourceforge.net/projects/netatalk/files/) and flag the new release tarball as the latest version

### Versioning Scheme

This project uses a custom variant of [Semantic Versioning](https://semver.org/).

Given a version number **MAJOR.MINOR.PATCH**, increment the:

1. **MAJOR** version when you make incompatible API changes
1. **MINOR** version when you add functionality, deprecate unused functionality, or introduce changes that require modification to configuration in existing deployment
1. **PATCH** version when you make backward compatible bug fixes, or add minor functionality

Historically, this project has used **alpha** and **beta** suffices for early major and minor releases, but this is not a practice at the time of writing.

## wikidata

Update [netatalk wikidata](https://www.wikidata.org/wiki/Q1235942):

1. Create a new *software version identifier* value
2. Define properties *publication date* and *version type*
3. Set rank of the latest version to *preferred rank*
4. Reduce the rank of the previous version to *normal rank*
5. Add two *references*, type *reference URL*, and point to the release notes as well as netatalk.io index page

This metadata will propagate to Wikipedia articles and elsewhere.

## Docker

Build and publish netatalk Docker images. **(This step is automated in the Release workflow)**

### Build and publish netatalk image

1. [Install Docker Engine](https://docs.docker.com/engine/install/) in your development environment.

2. Create and enable a cross-compilation builder.

```
docker buildx create --name mybuilder --bootstrap --use
```

3. Generate an auth token with your Docker Hub account (read/write/delete privileges).

4. Log in with your Docker Hub user, and pass the auth token when prompted.

```
docker login -u yourusername
```

5. Cross compile and tag Docker images with `docker buildx` and push to the Docker Hub container registry. We currently cross compile for 32bit/64bit x86, and 32bit/64bit ARM.

```
docker buildx build --push --platform=linux/386,linux/amd64,linux/arm/v6,linux/arm64 . -t netatalk/netatalk:latest -t netatalk/netatalk:4 -t netatalk/netatalk:4.0 -t netatalk/netatalk:4.0.0
```

7. That's it! Confirm that the new image is published in the right repository: https://hub.docker.com/u/netatalk

### Build and publish the webmin module container

With the same environment as above, run this command to build the container for amd64 and arm64.

```
docker buildx build --push --platform=linux/amd64,linux/arm64 . -t netatalk/webmin:latest -t netatalk/webmin:4.2.2 -f webmin_module.Dockerfile
```

## Debian deb packaging

This section is written from the perspective of a Debian package maintainer, but can be leveraged to build your own deb package for personal use or unofficial distribution. Please note that this is just *one* of many ways to package software for Debian. When in doubt, refer to official Debian documentation rather than this section. 

The modified Debian source code is managed in git in [Debian Salsa](https://salsa.debian.org/netatalk-team/netatalk). You can also get it with the `apt source netatalk` command (requires your release to have the package.)

### Environment prep

First off, install all [Debian packaging tools](https://www.debian.org/doc/manuals/debmake-doc/ch04.en.html) and configure the environment.

Then, read through the rest of the chapters in the linked manual before proceeding.

Leverage [chroot environments](https://wiki.debian.org/chroot) to have a clean system for building and testing. Note that debuild will create deb packages for the specific OS version it is running on, so chroot enables you to control this.

If needed, set up [cross-compilation](https://wiki.debian.org/CrossCompiling) to generate debs for architectures other than your actual machine.

### Prepare the Debian Source

1. Download the latest netatalk release tarball (should be non-bootstrapped)
1. Rename the tarball to match the debuild naming scheme, typically something like "netatalk_3.2.0.orig.tar.xz"
1. In the same dir as the tarball, clone the Debian Source from Salsa (see above)
1. Fetch the upstream references (create a new remote for the upstream git repo if needed.)

### New netatalk release (automated)

When working off the latest mainline release series (e.g. 3.x) you can use `gbp` to automate the process.

1. If you don't have a remote called "upstream", create it first

```
git remote add upstream https://github.com/Netatalk/netatalk.git
```

2. Fetch the latest references from upstream, `git fetch upstream`
3. Make sure the following branches have local checkouts: `debian/latest` `upstream/latest` `pristine-tar`
4. Merge the latest release tag

```
gbp import-orig --upstream-vcs-tag=netatalk-x-y-z --uscan
```

5. Indicate the latest version number when prompted, e.g. "3.2.0-ds"

A successful run should look something like this:

```
gbp:info: Launching uscan...
Newest version of netatalk on remote site is 3.2.0, local version is 3.1.18
       (mangled local version is 3.1.18)
 => Newer package available from:
        => https://github.com/Netatalk/netatalk/archive/refs/tags/netatalk-3-2-0.tar.gz
uscan warn: No files matched excluded pattern as the last matching glob: etc/spotlight/sparql_parser.c
uscan warn: No files matched excluded pattern as the last matching glob: etc/spotlight/sparql_parser.h
uscan warn: No files matched excluded pattern as the last matching glob: etc/spotlight/spotlight_rawquery_lexer.c
uscan warn: No files matched excluded pattern as the last matching glob: include/atalk/tdb.h
uscan warn: No files matched excluded pattern as the last matching glob: libatalk/talloc/talloc.c
uscan warn: No files matched excluded pattern as the last matching glob: libatalk/tdb/*
Successfully repacked ../netatalk--3-2-0.tar.gz as ../netatalk_3.2.0.orig.tar.xz, deleting 1 files from itgbp:info: Using uscan downloaded tarball ../netatalk_3.2.0.orig.tar.xz
What is the upstream version? [3.2.0] 
gbp:info: Importing '../netatalk_3.2.0.orig.tar.xz' to branch 'upstream/latest' (filtering out ['*/.git*'])...
gbp:info: Source package is netatalk
gbp:info: Upstream version is 3.2.0
gbp:info: Replacing upstream source on 'debian/latest'
gbp:info: Successfully imported version 3.2.0 of ../netatalk_3.2.0.orig.tar.xz
```

### New netatalk release (manual)

When working off older branches, i.e. 2.x, the following manual process can be used.

1. Check out the `upstream/old` branch (or equivalent)
1. Fetch references from the upstream remote
1. Do a merge commit with the upstream release tag
1. Resolve any conflicts (typically due to the Debian source removing certain files.)
1. Tag `upstream/x.y.z` (make sure you follow the naming convention)
1. Check out the `debian/old branch (or equivalent)
1. Do a merge commit with `upstream/x.y.z`
1. Resolve any conflicts
1. From the root of the salsa source, run `pristine-tar commit ../netatalk2_x.y.z.orig.tar.xz upstream/x.y.z` to create a pristine tar commit in the "pristine-tar" branch

### Local changes to the deb

1. Run `./debian/copyright-check` and commit any changes to "./debian/copyright_hints"
1. Manually merge relevant updates from "copyright_hints" to "copyright"
1. Make appropriate updates to any other files under "debian/"
1. Remove any obsoleted patches under "debian/patches"
1. Unfuzz patches that apply with fuzz, or not at all. e.g. `dquilt push 202_privacy.patch -f` ... edit then `dquilt refresh`
1. If needed, [create new patches](https://wiki.debian.org/UsingQuilt) with `dquilt` and put them under "debian/patches"
1. From the root of the Debian source, run `dch -v x.y.z~ds-n` (with appropriate versioning numbers) to generate the changelog
1. Write the changelog and commit
1. From the root of the Debian source, run f.e. `debuild -i -us -b` (adapt parameters to your needs)
1. If the build passes, check the lintian log
1. If there are any lintian warnings or errors, fix them
1. Test the created deb package in the parent directory by installing it with `dpgk`
1. Tag the release `git tag x.y.z~ds-n`
1. Push all branches (upstream/latest debian/latest pristine-tar) and tags (upstream/x.y.z debian/x.y.z~ds-n) to remote
1. You did it!
