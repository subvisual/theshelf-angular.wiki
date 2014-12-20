## Libraries

This project uses the following libraries:

- [AngularJS](http://angularjs.org/)
- [Sass](http://sass-lang.com/)
- [Gulp](http://gulpjs.com/)
- [Browserify](http://browserify.org/)
- [Traceur](https://github.com/google/traceur-compiler)

Along with many Gulp libraries (these can be seen in either `package.json`, or at the top of each task in `/gulp/tasks/`).


## AngularJS

The AngularJS structure follows a module based approach.

### Modules

#### Core module

The Core module is shared throughout the entire application.

This module is an aggregator of entities that the application will need. Example: common data services.

#### Feature modules

These modules are created per feature and aggregate all relevant code for each feature, ex: services, directives, ...

### File structure

Files are all located within `/app/js`, structured in the following manner:

```
/core
  constants.js  (any constant values that need to be available to Angular)
  index.js      (the core module on which to mount all other entities, loaded in main.js)
  on_run.js     (any functions or logic that need to be executed on app.run)
  routes.js     (all route definitions and logic)
  templates.js  (this is created via Gulp by compiling all views, and will not be present beforehand)
main.js         (the main file read by Browserify, also where the application is defined and bootstrapped)
/some_feature
  index.js      (the feature module on which to mount all feature logic, ex: controllers. loaded in main.js)
  example_controller.js
  exaple_directive.js
```

## Gulp

We're using Gulp for running build tasks.

### Web Server

Gulp is used here to provide a very basic node/Express web server for viewing and testing the application as it's built. It serves static files from the `build/` directory, leaving routing up to AngularJS. All Gulp tasks are configured to automatically reload the server upon file changes. The application is served to `localhost:3000` once the `server` task is run. To take advantage of the fast live reload injection provided by browser-sync, load the site at the proxy     address (which usually defaults to `server port + 1`, and which by default is `localhost:3001`.)

### Scripts

A number of build processes are automatically run on all Javascript files, run in the following order:

- **JSHint:** Gulp is currently configured to run a JSHint task before processing any Javascript files. This will show any errors in the code in the console, but will not prevent compilation or minification from occurring.
- **Browserify:** The main build process run on any Javascript files. This processes any of the `require('module')` statements, compiling the files as necessary.
- **Es6ify:** Browserify transform that transpiles ES6 to ES5.
- **Uglifyify:** Browserify transform that minifies the code using UglifyJS2.

The resulting file (`main.js`) is placed inside the directory `/build/js/`.

### Styles

Just one task is necessary for processing our Sass files, and that is `gulp-sass`. This will read the `main.sass` file, processing and importing any dependencies and then minifying the result. This file (`main.css`) is placed inside the directory `/build/css/`.

### Images

Any images placed within `/app/images` will be automatically copied to the `build/images` directory. If running `gulp prod`, they will also be compressed via imagemin.

### Views

When any changes are made to the `index.html` file, the new file is simply copied to the `/build/` directory.

HTML files inside `/app/js/` go through a slightly more complex process. The `gulp-angular-templatecache` module is used in order to process all views/partials, creating the `template.js` file briefly mentioned earlier. This file will contain all the views, now in Javascript format inside Angular's `$templateCache` service. This will allow to include them in the Javascript minification process, as well as avoid extra HTTP requests for views.

### Watching files

All of the Gulp processes mentioned above are run automatically when any of the corresponding files in the `/app` directory are changed. Running `gulp dev` will begin watching all of these files, while also serving to `localhost:3000`, and with browser-sync proxy running at `localhost:3001` (by default).

### Production Task

Just as there is the `gulp dev` task for development, there is also a `gulp prod` task for putting the project into a production-ready state. This will run each of the tasks, while also adding the image minification task discussed above. There is also an empty `gulp deploy` task that is included when running the production task. This deploy task can be fleshed out to automatically push the production-ready site to a hosting setup.

**Reminder:** When running the production task, gulp will not fire up the express server and serve the index.html. This task is designed to be run before the `deploy` step that may copy the files from `/build` to a production web server.

### Testing

A Gulp tasks also exists for running the test framework (discussed in detail in [Testing](http://github.com/groupbuddies/theshelf-angular/wiki/Testing)). Running `gulp test` will run all tests inside the `/test` directory and show the results (and any errors) in the terminal.