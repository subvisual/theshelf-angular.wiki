We include a simple framework for unit and end-to-end (e2e) testing via [Karma](http://karma-runner.github.io/), [Mocha](http://mochajs.org/), [Chai](http://chaijs.com/) and [Sinon](http://sinonjs.org/). In order to test AngularJS modules, the [angular.mocks](https://docs.angularjs.org/api/ngMock/object/angular.mock) module is used.

All of the tests can be run at once with the command

    gulp test

However, the tests are broken up into two main categories:

### End-to-End (e2e) Tests

e2e tests are carried out using the Angular library [Protractor](https://github.com/angular/protractor), which also utilizes Mocha.

All e2e tests are run with

    gulp e2e

It automatically updates the webdriver and starts the Selenium server.

For running single files, run the following commands

    gulp prepare_e2e
    gulp server
    protractor test/protractor.conf.js --specs test/e2e/test_helper.js, <spec_file>

#### Helper functions

There are some helper functions that help test development. Check them in e2e's *test_helper.js* file.

### Unit Tests

All unit tests are run with

    gulp unit

The default ```unit``` task runs *auto-watch* mode disabled by default. To watch files run it with the following flag:

    gulp unit --watch