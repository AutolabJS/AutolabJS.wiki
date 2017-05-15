List of tests to be implemented

1. After every evaluation in an execution node, the *results/* directory need to be committed back to the student repository.
1. Make the C driver (Driver.c) use exception handling using _setjmp()_ and _longjmp()_ functions. For concrete implementation ideas, see Chapter 13: Exceptions, [Object Oriented Programming with ANSI-C](https://www.cs.rit.edu/~ats/books/ooc.pdf), Prof. Axel Tobias Schreiner.
1. Use [npm](https://www.npmjs.com/) to create a build script; ignore tools such as Grunt, Gulp or Webpack for now. Make sure the npm script supports [JSHint](http://jshint.com/docs/cli/), [JSLint](http://jslint.com/function.html) and [JSLint Errors](http://jslinterrors.com/) checking. There might be scope for minifying the javascripts as well in the npm script. (complete)    
1. Replicate and solve the serialization problem raised in [this issue](https://github.com/prasadtalasila/JavaAutolab/issues/19). 
1. Integrate code coverage tool into the travis build.    
1. Unit, and functional tests for autolab components.    
    1. Unit tests for all the functions in the existing code using [mocha](https://mochajs.org/) and [jsmockito](http://jsmockito.org/). The tests are to be done on nodejs and browsers. The browsers to be supported are: firefox and chrome browsers.
1. Write/Modify the tests to run on the refactored code base.    
1. Integration and load tests for autolab components.    
1. Load / stress testing
1. Use [artillery](https://artillery.io/) to perform load testing on all the application components.    
1. Use [WebdriverIO](http://webdriver.io/) or an equivalent library for browser-based TDD and BDD testing.    
1. Containers have problems with files containing non-ascii characters. The reasons need to be known.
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
