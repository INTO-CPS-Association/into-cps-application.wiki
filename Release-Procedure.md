

# Release How-To
The mechanics of a release are the following:

0. [Optional] Check if there are download manager tools updates in the [development branch](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/commits/development) that can be moved into the [release branch](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/commits/master). The point here is that you can test the new tools while testing as part of this release. Follow the steps in [Activating the release](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/wiki/Release-Process#2-activating-the-release-au)

1. As part of a full release, move any open issues to the next milestone (create the next milestone, if it does not yet exist). Then close the milestone associated with the release.

2. Remove stale or inactive branches from origin.

3. Merge and Push the development branch into the master branch, check if [Github action](https://github.com/INTO-CPS-Association/into-cps-application/actions) succeeded. 
```console
    git checkout development
    git pull
    git checkout master
    git pull
    git merge development 
    git push
```

4. Test the artifacts from the [Github actions](https://github.com/INTO-CPS-Association/into-cps-application/actions) by downloading each artifact and run/test them in your local machine.

5. Run `gulp prep-release` from the `master` branch
   * this will: bump the version number and change the release suffix; push to GitHub.
   * By default, an RC is created.  Use `--rel` option to create a release instead. 
   * By default, a patch bump is made. Use `--vt minor|major` to create minor or major version bumps.
   * Examples:
       * The next command bumps v4.0.1 into v4.0.1-rc (v4.0.1-dev into v4.0.1-rc)
        ```console
            gulp prep-release 
        ```

       * The next command bumps v4.0.1-rc into v4.0.1
        ```console
            gulp prep-release --rel
        ```

       * The next command bumps v4.0.1 into v4.1.0
        ```console
            gulp prep-release --rel --vt minor
        ```

       * The next command bumps v4.0.1 into v5.0.0
        ```console
            gulp prep-release --rel --vt major
        ```

6. Verify that the artifacts from the [Github actions](https://github.com/INTO-CPS-Association/into-cps-application/actions) succeed again.

7. [Skip in case of release candidate!] Bump the patch version again and change the suffix back to dev; push again. 
    * The next command bumps v4.0.1 into v4.0.2-dev
```console
    gulp prep-new-dev
```

8. Merge the master branch into the development branch.

9. Download the artifacts from the [Github actions](https://github.com/INTO-CPS-Association/into-cps-application/actions), prepare zips, and upload to the release page on the [GitHub release page](https://github.com/INTO-CPS-Association/into-cps-application/releases). Be sure to type some release notes (see below).
   * The [GitHub release page](https://github.com/INTO-CPS-Association/into-cps-application/releases) is used to host releases. Creating the release page involves typing the release notes and uploading the binaries. For consistency, please use the [[Release Page Template]] for any new release notes. Release notes should draw attention to new features and provide minimal detail about how they are used.

10. [Skip in case of release candidate!] Sign the Mac OS version:
    1. Get [electron-sign.sh](https://github.com/overturetool/overture-release-scripts/blob/master/electron-app-sign.sh) (!! Last time sign-overture.sh ran OK... Remove me after try with the electron-app-sign.sh)
    2. Get certificates-master from private gitlab
    3. Run 
     ```
        ./electron-sign.sh app.zip
     ```
    4. Upload the now signed app.zip file into the release folder 



11. You are done, notify the stakeholders.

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