##Grunt Taskrunner

The grunt taskrunner enables quick optimization and developer tools to help along the way.

* Ensure you have [node.js](https://nodejs.org/en/) installed. Windows may require additional dependencies that can usually be solved by installing visual studio.
* Open Terminal (or Command Prompt with Node on Windows), and type `cd `. Next, drag your project directory into the window. You should have something that looks like this: `cd /path/to/your/projectfolder`. Hit Enter. This command changes the directory to your project.
* If it's the first time you are starting the project, type `npm install`. **If this is not the first time, skip this step.** This will install the node packages that Grunt needs to do it's tricks. 
* Next, simply type `grunt` and hit Enter.

##Grunt Tasks
As of this writing, the Gruntfile is set up with the following tasks;
* Concat - Combine multiple files into a single file to reduce http requests
* Uglify - Minify JS files to reduce filesize
* Sass - Convert Sass (`.scss`) to CSS
* Autoprefixer - Automatically add vendor prefixes to CSS attributes that need it
* Cssmin - Minify CSS files to reduce filesize
* Watch - Watch for changed files, and run the above tasks when it finds one
* BrowserSync - This creates a local server to test your project on. You can access this page on any device connected to your network. (watch terminal for the address) This means that you can pull up the same local website in several browsers and devices at once. Browsersync also inserts CSS without refreshing the whole page, and syncronizes things like scrolling, etc for all devices connected to the server.

##Updating Packages
Shouldn't need to do this too often, but here is the code to update to the latest version of node packages.

```
$ sudo npm install -g npm-check-updates
$ npm-check-updates -u
$ npm install
```