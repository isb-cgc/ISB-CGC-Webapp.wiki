<a id="sass"></a>

As part of our UI development work, we wanted to pull in and customize Bootstrap as went went. The current styles in the system were built on SASS while Bootstrap uses SCSS and to maintain both, we used a converter built on [Gulp](http://gulpjs.com/) to convert the shared variables file.

When the styles are compiled, they are put into the `static/css/styles.css` file rather than the `main.css` file. This was mostly to avoid conflicts and because they are compiled from different sources. ** The `templates/base.html` file no longer loads in the `static/css/main.css` file**. Going forward, the two likely need to be merged into one source and destination so that styles can be edited in a single place. This is mostly an artifact of two teams working simultaneously on a pre-compiled destination like this.

The `Gulpfile.js` file in the project root directory is used to convert the `variables.sass` file to SCSS for Bootstrap to import it. *We also enable auto-prefixing for browsers in that file* so that we can write for a single browser without having to worry about what prefixes we need to support.

To run and compile the styles you can
 1. Install [Node.js](https://nodejs.org/)
 2. Run `npm i` in the root project directory
 3. Run `gulp` on the command line

<b>Special Note for Windows Users</b><br />
There are several problems relating to symlinks and path length limits which make running gulp from within Vagrant difficult on a Windows machine. It's easier to use a Windows-installed NodeJS to run gulp from outside of Vagrant. To do this:
  1. Install [NodeJS](https://nodejs.org/) for Windows.
  2. Open the NodeJS command prompt as your current user (don't run as administrator)
  3. Install gulp globally by running `npm install gulp -g` on the command line.
  4. Change directories to the project directory.
  5. Run `npm i` on the command line.
  6. Run `gulp` on the command line. If this still gives you an error relating to missing packages, try installing each dependency (listed in package.json) separately with `npm install <package name>` from the command line.

Gulp will watch for changes in the `blink_sass` folder and recompile as necessary. Note that at the moment this is not hooked into vagrant automatically, but can be very simply in the `shell/vagrant-start-server.sh` file.
