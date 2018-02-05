We have a fixed release schedule. We release roughly once a month. There is a release plan for features but we can be flexible. If a planned feature is not ready, we don't delay the release -- the feature is pushed for the next release.

Milestones track each release and document the main features we plan to release. The milestones are named after the project months (M18, M25, etc.). Each release is done a few days after the end of the project month. So, for example M25 (January) is released on February 6.

Release Process
---

The release process has a few steps...

Around **1-1.5 weeks** before a release, an email is sent to inform key people about any new features/changes that are coming in the release. The key people are: WP1, WP4, WP5, Tool Tsar, Workflows Owner, Examples Owner.

Around **2-3 days** before a release, a release candidate should be sent to the tool tsar (and a few other key people that expressed interest) for testing any new features.

The mechanics of a release itself are pretty simple. Basically, it boils down to the following:

1. run `gulp prep-release`
 * this will: bump the version number and change the release suffix; push to GitHub (so Jenkins builds); bump the version again and change the suffix back to dev; push again
 * By default, an RC is created.  Use `--rel` option to create a release instead. 
 * By default, a patch bump is made. Use `--vt minor|major` to create minor or major version bumps.
2. Once Jenkis builds, download the packages (http://overture.au.dk/into-cps/into-cps-app/master/) and upload to the release page on GitHub. Be sure to type some release notes (see below)
3. For full releases (non RC), clean up issues and milestones (see below).

Issues and Milestones
---
As part of a full release, move any open issues to the next milestone (create the next milestone, if it does not yet exist). Then close the milestone associated with the release.

Making a release page
---
The [GitHub release page](https://github.com/into-cps/intocps-ui/releases) is used to host releases. Creating the release page involves typing the release notes and uploading the binaries. For consistency, please use the [[Release Page Template]] for any new release notes. Release notes should draw attention to new features and provide minimal detail about how they are used.

Version Numbering
---
We use semantic versioning: `X.Y.Z`
* `X`: Major versions. Compatibility-breaking changes
* `Y`: Minor versions. New functionality; maintains compatibility
* `Z`: Patch versions. Bug fixes; maintains compatibility

Labels are used to distinguish between stable releases and unstable development builds:
* `-dev` for development versions. Users should avoid these
* `-rc` for release candidates. Only 1 built per version
* Null suffix for releases. Only 1 built per version

The version is set in a few json config files (but use the `prep-release` gulp task to take care of this). And, of course, the GitHub release page.


Building binaries
---
The command to build standalone packages is `gulp package`. It comes in 4 flavours:
 * `gulp package-win32` builds Windows binaries (32 and 64 bit)
 * `gulp package-darwin` builds MacOS binaries (64 bit only)
 * `gulp package-linux` builds Linux binaries (64 bit only)
 * `gulp package-all` builds binaries for all 3 platforms.

The Jenkins build server automatically builds packages for the master branch, so you can always grab the latest binaries from: https://build.overture.au.dk/jenkins/job/into-cps-ui/. For releases, it is **mandatory** to use Jenkins-built packages.