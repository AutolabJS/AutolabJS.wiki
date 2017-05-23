List of tests to be implemented

1. Choice of testing libraries for the project

    | Kind of Tests | Library  |
    |-------- |:----------:|
    | Requirements tests | cucumber.js |
    | unit tests | [mocha](https://mochajs.org/) + jsmockito |
    | assertions library | chai.js |
    | test doubles | sinon.js |
    | code coverage tool in travis | istanbul.js |
    | headless browser-based testing | nightmare.js |
    | (to be used with mocha and chai for functional tests) |  |
    | high-level selenium-driver with own assertions | nightwatch.js |
    | (easy to use; to be used with mocha for functional tests) |  |
    | low-level, but sensible selenium-driver | webdriverIO.js |
    | (to be used with mocha and chai for functional tests) |  |
    | Automation of browser tests | [Saucelabs](https://saucelabs.com/) |
    | Load tests | [artillery](https://artillery.io/) |
 



1. Unit, and functional tests for autolab components.    
    1. Unit tests for all the functions in the existing code using [mocha](https://mochajs.org/) and [jsmockito](http://jsmockito.org/). The tests are to be done on nodejs and browsers. The browsers to be supported are: firefox and chrome browsers.
1. Write/Modify the tests to run on the refactored code base.    
1. Integration and load tests for autolab components.    
1. Tests for web content layout in a browser. See [reftests](http://web-platform-tests.org/writing-tests/reftests.html), [web platform tests](http://web-platform-tests.org/) and [wptrunner](https://github.com/w3c/wptrunner)    

See this [post](http://blog.strafenet.com/2014/07/03/end-to-end-javascript-testing-is-easy-the-minimal-way-to-do-it/) by Chris. It puts all the tools together. Another [comprehensive post](https://www.codementor.io/javascript/tutorial/javascript-testing-framework-comparison-jasmine-vs-mocha) by David Tang.


### References ###    
https://www.sitepoint.com/unit-test-javascript-mocha-chai/    
https://www.keithcirkel.co.uk/why-we-should-stop-using-grunt/    
https://www.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/    
https://www.npmjs.com/browse/keyword/load%20test    
https://www.npmjs.com/package/karma    
http://thejsguy.com/2015/01/12/jasmine-vs-mocha-chai-and-sinon.html    
https://www.codementor.io/nodejs/tutorial/unit-testing-nodejs-tdd-mocha-sinon    
https://www.codementor.io/nodejs/tutorial/unit-testing-tdd-node-js-nockjs-part-2    
http://thejsguy.com/2015/02/28/end-to-end-testing-with-phantomsjs-and-casperjs.html    
