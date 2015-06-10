# Testing the widgets
Testing of your code can be very useful. However, testing of JavaScript code can be quite tricky, because it is a client side language and therefore needs a browser. This chapter explains how we solved this problem and which techniques we are using. We hope this chapter will help you by setting up some of the most important parts of your test suite.

## Techniques and frameworks
We are using a combination of frameworks and techniques. Because we are testing JavaScript code, there is the need for a browser. However, on our server we are not running any browsers. We do have [NodeJS](https://nodejs.org/) to our disposal. We have chosen for a combination of the following tools:

- [Mocha](http://mochajs.org/)
- [PhantomJS](http://phantomjs.org/)
- [CasperJS](http://casperjs.org/)
- [Mocha-CasperJS](https://github.com/nathanboktae/mocha-casperjs)
- [Should](http://shouldjs.github.io/)
- [Chai](http://chaijs.com/)

### Mocha
Mocha is a very rich JavaScript test framework with a clear syntax. Please read the [documentation of Mocha](http://mochajs.org/) for a full description of the features that are provided by Mocha. Because we are using a wrapper called Mocha-CasperJS it is possible that not all features of Mocha are available. Why are we using that wrapper? Because Mocha itself is "just" a test framework. We also need a headless browser with which we can navigate throught the widget.

### CasperJS
CasperJS provides a way to script your way throught a web page. It makes it easy to browse from one page to another, click on button, fill in forms and send them and following hyperlinks. CasperJS come with quite a large [documention](http://docs.casperjs.org/en/latest/). Under the hood, CasperJS uses PhantomJS.

### PhantomJS
PhantomJS is a headless browser which have been evolving quite a while. The first stable release was in [January 2011](https://github.com/ariya/phantomjs/releases/tag/1.0.0).

### Mocha-CasperJS, Should & Chai
We are using Mocha-CasperJS because it gives the opportunity to combine both CasperJS and Mocha into one single command: `$ mocha-casperjs`. Mocha-CasperJS comes with Should and ChaiJS. Should an Chai are both assertion libraries that are using a chaining language. This results in a very easy to read syntax, like:

```js
(5).should.be.exactly(5).and.be.a.Number;
```

A more detailed example of the easy syntax of should can be found [here](https://github.com/shouldjs/should.js#example). We encourage to quickly read the [documentation](http://shouldjs.github.io/) of Should to make yourself familiair with at least the existence of some methods.

NOTE: Put here some stuff about Chai. At the time of writing this page, the chaijs.com website was down.

__NOTE:__ we seem to have experienced that the should and expect syntac that is provided by mocha-casperjs, does not provide all features of these frameworks. So we have decided to manually install them by putting them in the package.json and load them at the beginning of our test file.


## Installation / Setup
__NOTE:__ Make sure are files that are mentioned below, are in the same directory. If you put them in a different directory, it is at your own risk.

We have chosen to make use of a package.json file in combination with a Makefile. The package.json file is used for some meta data about the version and who have written the test file. But also, and this is actually the most important reason why we have chosen for a package.json, we can use the "dependencies" attribute to maintain the used modules. More information about the package.json file can be found on the [npm website](https://docs.npmjs.com/files/package.json). The dependencies section of our package.json file looks like this:

```json
{
    "dependencies": {
        "mocha-casperjs": "0.5.x",
        "chai": "2.2.x",
        "should": "6.0.x",
        "util": "0.10.x"
    }
}
```

We are making use of the following Makefile:

```makefile
test:
    @# Make sure we are not having too much modules.
    @npm prune

    @# Make sure we have the required modules.
    @npm install

    @# Run the test.
    @./node_modules/.bin/mocha-casperjs test.js --reporter=xunit > testlog.xml

.PHONY: test
```

When the test command from this file is executed, a couple of actions are performed. First, all node modules that are no longer used, but that are still in the node_modules directory, are removed. This is done by the `npm prune` command. The `@` prefix is used to suppress the output of the file. Second, the node modules that are required, but not yet installed, are installed by the execution of the command `npm install`.

The next line of code is the most important part. There are four parts in this line. The first is the execution of the mocha-casperjs module: `./node_modules/.bin/mocha-casperjs`. There is not much to explain about it. The second part is the name of the file that contains the tests. We called it `test.js`. You could name it whatever you want. Be sure to change the name in the Makefile is you do.

The next two parts are about the output of the command. We want to use this test script for our continous integration process which requires an xml input. Therefore we are using xunit as reporter: `--reporter=xunit`. More reporters can be found on the [Mocha website](http://mochajs.org/#reporters). We want the output to be available for the continous integration software, so we are writing the output to an xml file: `> testlog.xml`.

There are more command line options. These can be found [here](https://github.com/nathanboktae/mocha-casperjs#command-line-options).

At this point there is no test file yet. But when we have written our tests, we can run them by executing the following simple command:

```bash
$ make test
```

## Writing the tests
Finally, we have reached the part about writing the test. At this point you can create the file in which you will write your tests. We called this file "test.js". You can name it whatever you want. If you wish to use a different name, note that you need to change the name you used in the Makefile. Put all of the files (the package.json, the Makefile and test.js) in the same directory at the same level. If you wish to use different directories or levels, you have to change some paths in the files.

At this point we assume you have followed all previous steps and you have the following files:

- package.json, containing the dependencies
- Makefile, containing the npm command and the execute command for mocha-casperjs
- an empty test.js file.

Open your test.js file. At the top of the file we will include some of the node modules we will be using:

```js
// test.js
var chai_expect = require('chai').expect;
var should = require('should');
var util = require('util');
```

If we would be using just CasperJS, we would have to _create_ the Casper object. Mocha-CasperJS have already done this for us. However, we have to _start_ the casper instance. This will be done with `casper.start();`. Don't worry, below we will show you how this is done. First, we are explaining you some things.

After starting the casper instance, we can set some options. All available options can be found in the documentation of CasperJS, click [here](http://docs.casperjs.org/en/latest/modules/casper.html#index-1) to see all these options. Note this, normally the options would be set during the creation of the casper object. But we do not have to create this object, indeed we _can't_ create it. But Casper options can be set and changed after starting the instance. Read the documentation for other options you would like to set.

Sometimes it is desired to show the browser's console log during the execution of the tests. This can be done by the following piece of code:

```js
casper.on('remote.message', function (msg) {
    this.log(msg, remoteMessagesLogLevel);
});
```

The "remoteMessageLogLevel" is a variable we have set in this document. We have put it in a variable, so that we do not have to search in the code when we would like to change the log level. We can change all settings at one single point in the code.

There are 4 levels of logging:

- debug
- info
- warning
- error

More information about the logging of CasperJS can be found [here](http://docs.casperjs.org/en/latest/logging.html).

Mocha provides us with some nice [hooks](http://mochajs.org/#hooks). There are four hooks: `before()`, `after()`, `beforeEach()` and `afterEach()`. We recommend to put the initialisation of Casper in a before hook. This will ensure that Casper is initialized correctly, before starting any other actions. Combining all the knowledge of above, will lead to the following test.js file:

```js
// test.js

var chai_expect = require('chai').expect;
var should = require('should');
var util = require('util');

/*
 * Global settings.
 */
var logLevel = "debug";
var remoteMessagesLogLevel = "debug";

/* End of global settings. */

before(function configureCasper () {
    casper.start();
    casper.options.verbose = false;
    casper.options.logLevel = logLevel;

    casper.options.pageSettings = {
        "localToRemoteUrlAccessEnabled": true
    };

    // Log the browser console log messages by using the CasperJS log feature.
    casper.on('remote.message', function (msg) {
        this.log(msg, remoteMessagesLogLevel);
    });
});
```

Casper comes with the handy feature of navigating throught your web page. For all the features that are built-in in the Casper prototype, take a look at [this page](http://docs.casperjs.org/en/latest/modules/casper.html#casper-prototype). We will be using the code snippet below:

```js
function openSettingsPage () {
    casper.log("Executing the \"openTheSettingsPage\" before hook.", "info");

    // Go to the settings page.
    casper.thenOpen("http://localhost:8080/settings/index.html");

    casper.waitForSelector(".new-apps-button",
        function then () {
            // Then nothing, just be sure we are the correct page.
        }, function onTimeout () {
            casper.log("Could not load the settings page.", "error");
        }, 5000
    );
}
```

In this example we are opening a specific page of the FPAI. The same can be done for testing a widget. The `casper.log` is used to tell us we are entering this function. Next we are opening the web page. As you can see, we are using `.thenOpen()` and not `.open()`. The use of `.thenOpen()` gives us the possibility to execute this function at multiple points in the testing process. When we would like to return to the main page, it is most likely we have been executing other actions before returning to this page. Using `.thenOpen()` makes sure we are waiting with opening the page until the previous command is finished with it's execution.

Then you can see we are waiting for a specific selector: `casper.waitForSelector()`. Sometimes it could take a while before a page have been loaded. Casper does not take this loading time in concern. The `.waitForSelector()` forces Casper to wait until this selector was found on the page. So, in other words we tell Casper to "wait till the page is loaded". The [default wait timeout](http://docs.casperjs.org/en/latest/modules/casper.html#waittimeout) is 5000 milliseconds. Why we have put the 5000 ms in the code? Let's rephrase it. At _this_ time, the default is 5000 ms. There is a possibility Casper will change this in the future. By putting the value 5000 hard in our code, we ensure that changing this waiting timeout will not effect our tests.

As you can see, we have put this code in a seperate function. There is a reason for this. Throughout the testing process we would like to return to this page. Instead of rewriting this code every time we want to return to this page, we can now simply call the function `openSettingsPage()` and we will be returned to this page. All the hassle about waiting timeouts and waiting for selectors is none of our concern anymore. It is handled by this single function.

Let's make an example test. See the code snippet below.

```js
describe('Testing the settings page:', function () {
    describe("testing some general stuff,", function () {
        before("Open the settings page.", function openTheSettingsPage () {
            openSettingsPage();
        });

        it('should give the settings page', function () {
            expect(casper.getHTML('title')).to.have.string("FlexiblePower Suite");
        });
    });
});
```

So what is going on here? The `describe()` function bundles multiple tests. It makes both the output and code more readable. We suggest you try play around with it to make yourself comfortable with it. More interesting is the next part:

```js
before("Open the settings page.", function openTheSettingsPage () {
    openSettingsPage();
});
```

As you can see, we are navigating to the settings page. We are doing this _before_ doing something else in this test case. And we are doing this by simply calling the function `openSettingsPage()`. Do you see how clean our code is by seperating these concerns?

Next, we are doing a simple check. We are checking wether we are at the correct page. We now, this is not a solid check, but we are providing a sample. We are sure you can think of a better way. Feel free to use that way in your own code. Let's get a little deeper in the test. You have probably already figured out which part is the test. If not, it is this part:

```js
it('should give the settings page', function () {
    expect(casper.getHTML('title')).to.have.string("FlexiblePower Suite");
});
```

`it()` marks we are performing a test. The string "should give the settings page" is just used for readability. When this test fails, you will be able to see a more readable output: "Testing the settings page: testing some general stuff, _should give the settings page_".

This is followed by the actual assertion. The assertion is quite readable. It says: "We expect the title to have the string 'FlexiblePower Suite'". Note the following: we are using a method from the casper object here, the [`.getHTML()`](http://docs.casperjs.org/en/latest/modules/casper.html#gethtml). Casper comes with a lot [more](http://docs.casperjs.org/en/latest/modules/casper.html#casper-prototype) of these methods. These methods can only be accessed from within the hooks or the test cases. They are not accessable outside the test cases. So keep that in mind when you start yelling at your tests when they refuse to work.

The rest of the assertion is quite readable and does not need any further explaination. Combining all the above knowledge, will lead to the following test.js file:

```js
// test.js

/*
 * Importing necessary modules.
 */

var chai_expect = require('chai').expect;
var should = require('should');
var util = require('util');

/* End of importing modules. */


/*
 * Global settings.
 */

var logLevel = "debug";
var remoteMessagesLogLevel = "debug";

/* End of global settings. */


/*
 * Functions used for navigation.
 */

function openSettingsPage () {
    casper.log("Executing the \"openTheSettingsPage\" before hook.", "info");

    // Go to the settings page.
    casper.thenOpen("http://localhost:8080/settings/index.html");

    casper.waitForSelector(".new-apps-button",
        function then () {
            // Then nothing, just be sure we are the correct page.
        }, function onTimeout () {
            casper.log("Could not load the settings page.", "error");
        }, 5000
    );
}

/* End of navigation functions. */


/*
 * Before the actual testing.
 */

before(function configureCasper () {
    casper.start();
    casper.options.verbose = false;
    casper.options.logLevel = logLevel;

    casper.options.pageSettings = {
        "localToRemoteUrlAccessEnabled": true
    };

    // Log the browser console log messages by using the CasperJS log feature.
    casper.on('remote.message', function (msg) {
        this.log(msg, remoteMessagesLogLevel);
    });
});

/* End of before hooks. */


/*
 * The actual testing.
 */

describe('Testing the settings page:', function () {
    describe("testing some general stuff,", function () {
        before("Open the settings page.", function openTheSettingsPage () {
            openSettingsPage();
        });

        it('should give the settings page', function () {
            expect(casper.getHTML('title')).to.have.string("FlexiblePower Suite");
        });
    });
});

/* End of testing. */
```

## Execute the tests
Let's try our tests. At this point we expect you have followed all previous steps and you have the following files:

- package.json, containing the dependencies
- Makefile, containing the npm command and the execute command for mocha-casperjs
- a test.js file, containing some tests.

First, navigate to the directory with the files. To start the testing, execute the following command:

```bash
$ make test
```

That's it? Yes, that's it. Your tests are now executing. Your web page can't be found? Did you start the server?

In your terminal, you can see what we have explained earlier: all superfluous modules are removed, the required modules are installed and the tests are executed. The output is written to the testlog.xml file.

We hope this manual is helping you to set up your test environment. If you still have any question, _please_ contact us. We really appreciate all of your feedback. If you ask your question, we will be able to help other developers as well.
