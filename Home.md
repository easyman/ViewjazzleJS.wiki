# ViewjazzleJS

ViewjazzleJS provides a mechanism for running Jasmine tests for multiple web UI screen sizes using PhantomJS.

* Defines a parameterised input to PhantomJS
* Provides a configuration module to define the viewport sizes (responsive modes) and additional parameters.
* Option to render image of failed tests.
* Option to provide configuration of Jasmine Console Reporter - default set to TeamCity.

_You will need to write a custom reporter that can group tests in a similar way to the custom TeamCity reporter if you want to use ViewjazzleJS with any other Jasmine console reporter. An example custom Tap reporter is also provided in the repo._

## Supports command-line named parameters
Named parameters can be combined in any order, and will override any viewjazzle.config settings.
```
-cookies "cookie-name,cookie-value,cookie-name,cookie-value" (string array-like values)
-render true/false
-reporter tap/teamcity
-spec jasmine-spec-file-path.js
-url http://domain/page
-viewports [[1024,768][768,1024]] (array of viewports, the convention is [width,height])
```
#### A note on cookies
You may specify a string of name-value pairs for any cookies you need to set for the page you are going to run viewjazzle tests against.

All cookies are cleared by default for each of the viewport tests.

#### A note on viewports
You may specify an array of viewport arrays to define each of the viewports you want to tests. The viewport array uses the convention [width,height]. e.g. [[1024,768]]

This will run the viewjazzle tests at just the landscape window size of 1024 pixels wide x 768 pixels high.

## Usage examples
### Command-line
```
phantomjs viewjazzle.js -spec jasmine-spec-file-path.js -url http://domain/page
phantomjs viewjazzle.js -spec jasmine-spec-file-path.js -url http://domain/page -reporter tap
phantomjs viewjazzle.js -spec jasmine-spec-file-path.js -url http://domain/page -viewports [[1024,768][768,1024]]
phantomjs viewjazzle.js -spec jasmine-spec-file-path.js -url http://domain/page -cookies "cookie-name,cookie-value,cookie-name,cookie-value"
phantomjs viewjazzle.js -viewports [1024,768]] -url http://domain/page -spec jasmine-spec-file-path.js
```
### viewjazzle-config.js ###
The viewjazzle.config file allows you to set global defaults for all the viewjazzle tests. You can specify named parameters to override these in the command line call. Typically, set all your globals here, then just override as needed for specific test cases.
```
/*global exports */
/* define your viewjazzle configuration */
exports.consoleReporter = 'jasmine.vj_teamcity_console_reporter.js';
exports.jasmineReporter = 'TeamcityReporter';
exports.testMessages = {
	testFailed: 'testFailed',
	testSuiteFinished: 'testSuiteFinished'
};
exports.ignoreMessages = ['minimal-ui'];
exports.jsLibraryPath = '';
exports.libPath = 'lib/jasmine-1.3.0/';
exports.render = false;
exports.timeout = 10000;
exports.viewports = [{ width: 1400, height: 768 }, { width: 1024, height: 768 }, { width: 768, height: 1024 }, { width: 320, height: 640 }];
```
#### exports.consoleReporter
Filename of the console reporter you want to use.

#### exports.jasmineReporter
Reporter name - related to the exports.consoleReporter specified above.

#### exports.testMessages
Tells viewjazzle what test messages to look for when managing the message logs coming from the console reporter.

#### exports.ignoreMessages
An array of string values representing console messages that might be raised by PhantomJS but that you want to ignore.

#### exports.jsLibraryPath
When you require jQuery or any other JS library to be loaded into the web page under test.

#### exports.libPath
Jasmine test library path.

#### exports.render
Render failed tests to file.

#### exports.timeout
Duration in ms before exiting viewjazzle if something goes wrong.

#### exports.viewports 
Array of viewport sizes to test. Tells PhantomJS what size page to use when running tests. The suite of tests are run entirely for each viewport.

### Jamsine Spec file example
Write your Jasmine tests as usual. However, there are some specific points to be aware of. Firstly, PhantomJS iterates over each test case at each of the viewport sizes (your tests will run N number of times for the number of viewport sizes you define in your config module). Secondly, we are using jQuery to do the DOM selection as well as define the viewport size within the tests. You may wish to use your own native selectors or JS library, in which case, simply write your spec file accordingly.

Within the Jasmine spec file we get the screen size (width and height) so we can run tests against these values. We output the viewport variable as part of the test name so we can see this in the console reporter.
```
/*global window, describe, it, expect */
(function (window, $) {

    'use strict';

    var screen = {
            width: $(window).width(),
            height: $(window).height()
        },
        viewport = screen.width + 'x' + screen.height;

    describe('Homepage viewport tests ' + viewport, function () {
        it('Mobile menu visible', function () {
            if (screen.width <= 768) {
                expect($('header nav ul.small-screen').css('display')).toBe('block');
            } else {
                expect($('header nav ul.small-screen').css('display')).toBe('none');
            }
        });
    });
}(this, this.jQuery || this.$));
```

### Console reporters
#### TeamCity
In order to get control of the Jasmine test output we use a custom reporter file - in this case, TeamCity.

I found a great TeamCity reporter by Larry Myers (https://github.com/larrymyers) that I used as a template to create my own custom reporter for TeamCity. The customised TeamCity reporter is included in this repo in the \lib\jasmine-1.3.0 folder.

#### Tap
Based on the work done with the TeamCity reporter, I created a basic Tap reporter, again this is included in the repo in the \lib\jasmine-1.3.0 folder.

**You will need to modify the viewjazzle-config.js file when using the Tap reporter** 
```
exports.consoleReporter = 'jasmine.vj_tap_console_reporter.js';
exports.jasmineReporter = 'TapReporter';
```
If you want to render failed tests you need to tell viewjazzle what a failed message looks like so it can catch the failure. The following modification of viewjazzle-config is also needed:
```
exports.testMessages = {
	testFailed: 'not ok',
	...
}
exports.render = true;
```

#### Other reporters
You should be able to create your own reporter based on these customisations, feel free to write your own.

### Related sources
PhantomJS https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage

Jasmine http://pivotal.github.io/jasmine/ standalone https://github.com/pivotal/jasmine