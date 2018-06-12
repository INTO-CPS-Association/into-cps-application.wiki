
The INTO-CPS Application is the frontend of the INTO-CPS Tool Chain. It is used
to configure and run FMI-based co-simulations. Other features include model
checking, test automation and design space exploration.

The App is primarily a UI. Most of the modelling and simulation work is done by
the INTO-CPS tools themselves. These can be downloaded from within the app.  

![The INTO-CPS Application](https://github.com/INTO-CPS-Association/into-cps-application/blob/development/src/resources/screenshot.png?raw=true "The INTO-CPS App")

For information on **integrating functionality to the INTO-CPS Application** see [New Feature Integration](https://github.com/INTO-CPS-Association/into-cps-application/wiki/New-Feature-Integration)

For information on **NPM and Gulp** and **How to Build the Application** see [NPM Gulp Tasks](https://github.com/INTO-CPS-Association/into-cps-application/wiki/NPM-Gulp-Tasks). 

For **Accessing Global Information/Services** e.g. active project and settings see [Common TypeScript Use Cases](https://github.com/INTO-CPS-Association/into-cps-application/wiki/Common-TypeScript-Use-Cases).

Development
---
For an editor, [Visual Studio Code](https://code.visualstudio.com/) is a good choice. It's
cross-platform and is actually built on top of Electron. That said, you can use
whatever you want.

Further developer info is available in https://github.com/into-cps-association/into-cps-application/wiki

Latest builds
---
The master branch is built automatically on git pushes and the output, for
successful builds, is uploaded to: http://overture.au.dk/into-cps/into-cps-app/master/latest/

These builds represent ongoing work. They have not been fully tested and are
not guaranteed to work. Normally, you are advised to use one of the
[releases](https://github.com/into-cps/intocps-ui/releases) .