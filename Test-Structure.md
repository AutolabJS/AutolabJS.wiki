This page explains the overall test structure followed in AutolabJS project, i.e. the order of component startup and destruction in the testing structure. For general conventions on JavaScript testing, please see [Testing in Javascript](https://github.com/AutolabJS/autolabcli/wiki/Testing-in-JavaScript) series.      

## Test Structure
The test structure for AutolabJS is as follows:
```
  execution_nodes/
    test/
      execute_nodeTest.js
    execute_node.js
    test.sh
    package.json
    ... Other files

  load_balancer/
    test/
      load_balancerTest.js
      statusTest.js
    load_balancer.js
    status.js
    test.sh
    package.json
    ... Other files
 
  main_server/
    test/
      main_serverTest.js
      adminTest.js
      databaseTest.js
    main_server.js
    admin.js
    database.js
    test.sh
    package.json
    ... Other files
 
  util/
    test/
      loggerTest.js
      environmentCheckTest.js
    logger.js
    environmentCheck.js
    test.sh
    package.json
    ... Other files
 
  tests/
    unit_tests/
      data/
      helper_scripts/  
      ...test files

    functional_tests/
      data/
      helper_scripts/
      shell/
      bats/
      env.conf
      test.sh
      ...other files

    deployment_tests/
      data/
      helper_scripts/
      shell/
      bats/
      test/
      env.conf
      test.sh
      ...other files

    test_modules/
      data/
      helper_scripts/
      bats/ 
      ...test files
     
    test_runner.sh
    ...Other files
  ...Other Directories
```

A brief explanation of the above structure is as follows:     

The tests are divided into two parts.
   *  Component specific tests
   *  Multi component tests     

1. Component specific tests:

   1. In component specific tests, all the test files are located in the `test` subdirectory of the component. 
      For example, for `main_server` we have a `main_server/test` directory which holds the unit tests for now.
   1. The execution of these tests are handled by the `test.sh` script, present in the component subdirectory, 
      which takes value of a user provided environment variable `TEST_TYPE` for executing different tests.     

      This invocation of this script is as follows      
      ```
        TEST_TYPE='TYPE_OF_TEST' bash test.sh
      ```     
   1. Currently, `TEST_TYPE` can be any of `UNIT`, `FUNCTIONAL`, `INTEGRATION`, or `THROUGHPUT` tests. Only `UNIT` 
      tests have been implemented right now. The call graph for the same can be found on the unit tests page.

1. Multi component tests:

   1. Multi component tests test the result of multiple components working with each other.
   1. These tests are located in the `tests` directory of the project. All the related test files can be found here.
   1. We distinguish these tests as:
      1. [Unit tests](https://github.com/AutolabJS/AutolabJS/wiki/Unit-Tests)
      1. [Functional tests](https://github.com/AutolabJS/AutolabJS/wiki/Functional-Tests)
      1. [Deployment tests](https://github.com/AutolabJS/AutolabJS/wiki/Deployment-Tests)
      1. Integration tests (Not yet implemented)
