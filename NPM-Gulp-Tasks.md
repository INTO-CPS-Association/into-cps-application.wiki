Node Package Manager (NPM) is a package management system used to maintain packages used by the application.  
Gulp is a build system used to build the application.

**New NPM dependencies:** Execute `npm install`
**New Bower dependencies:** Execute `gulp init`
**Build INTO-CPS Application:** Execute `gulp build`

* `gulp watch` is very useful. It will automatically detect when you save a file and run the corresponding build task so you only have to refresh the app when developing
* If new dependencies have been introduced, you will have to rerun
`npm install` (for changes to `package.json`) or `gulp init` (for changes to
`typings.json` or `bower.json`).