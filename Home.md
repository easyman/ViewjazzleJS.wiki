# ViewjazzleJS

ViewjazzleJS provides a mechanism for running Jasmine tests for multiple web UI screen sizes using PhantomJS.

* Defines a parametrised input to PhantomJS e.g. phantomjs viewjazzle.js [jasmine-spec-file] [target-url].
* Provides a configuration module to define the viewport sizes (responsive modes) and additional parameters.
* Option to render image of failed tests.
* Option to provide configuration of Jasmine Reporter with TeamCity - (you will need to write a custom reporter that can group tests in a similar way the TeamCity reporter does if you want to use ViewjazzleJS with any other Jasmine console reporter). An example Tap reporter is also provided.

## Usage
### Command-line
```
phantomjs viewjazzle.js [specfilepath] [url]

phantomjs viewjazzle.js spec/your-jasmine-spec.js http://your.website.com/
```

### viewjazzle-config.js ###
```
/* global exports */
/* define your viewjazzle configuration */
exports.consoleReporter = 'jasmine.teamcity_console_reporter.js';
exports.jasmineReporter = 'TeamcityReporter';
exports.testMessages = {
	testFailed: 'testFailed',
	testSuiteFinished: 'testSuiteFinished'
};
exports.jsLibraryPath = '';
exports.libPath = 'lib/jasmine-1.3.0/';
exports.render = false;
exports.timeout = 10000;
exports.viewports = [{ width: 1400, height: 768 }, { width: 1024, height: 768 }, { width: 768, height: 1024 }, { width: 320, height: 640 }];
```

#### exports.jsLibraryPath
if you need to load jQuery or any other JS library into the web page under test (because it is not loaded as part of the target URL page) then specify the library file-path and name.

### Jamsine Spec file example
Write your Jasmine tests as usual. However, there are some specific points to be aware of. Firstly, PhantomJS iterates over each test case at each of the viewport sizes (your tests will run N number of times for the number of viewport sizes you define in your config module). Secondly, we are using jQuery to do the DOM selection as well as define the viewport size within the tests. You may wish to use your own native selectors or JS library, in which case, simply write your spec file accordingly.

Within the Jasmine spec file we get the screen size (width and height) so we can run tests against these values. We output the viewport variable as part of the test name so we can see this in the console reporter.
```
/* global window, describe, it, expect */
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

**You will need to modify the viewjazzle-config.js file when using the Tap reporter** if want to render failed tests. This basically tells viewjazzle what a failed message looks like so it can render the failure.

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