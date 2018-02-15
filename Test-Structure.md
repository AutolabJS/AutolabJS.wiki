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
      ...test files

    deployment_tests/
      data/
      helper_scripts/
      ...test files

    test_modules/
      data/
      helper_scripts/ 
      ...test files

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
   1. The execution of these tests are handled by the `test.sh` script, present in the component subdirectory, which
      takes value of a user provided environment variable `TEST_TYPE` for executing different tests.     

      This invocation of this script is as follows      
      ```
        TEST_TYPE='TYPE_OF_TEST' bash test.sh
      ```     
   1. Currently, `TEST_TYPE` can be any of `UNIT`, `FUNCTIONAL`, `INTEGRATION`, or `THROUGHPUT` tests. Only `UNIT` 
      tests have been implemented right now. The call graph for the same can be found in the unit tests section.

1. Multi component tests:

   1. Multi component tests test the result of multiple components working with each other.
   1. These tests are located in the `tests` directory of the project. All the related test files can be found here.
   1. We distinguish these tests as:
      1. Unit tests
      1. Functional tests
      1. Deployment tests
      1. Integration tests (Not yet implemented)
   The call graph for the multi component tests can be seen below.

### Call graph

```
tests/test.sh
  | uses
  |-------> environment.conf
  | uses
  |-------> process_pid.txt (created by tests/test.sh; stores pids of the node processes) 
  | runs
  |-------> unit_tests/test.sh (runs all the unit tests)
  |           | uses
  |           |-------> environment.conf
  | runs
  |-------> functional_tests/autolab.sh (runs all the functional tests)

deployment_tests/test.sh (runs all the deployment tests)

```     



## Unit Tests
Unit testing is a testing method by which functionality and operation of individual units of source code are tested to determine whether they are fit for use.

The main file for running all unit test is located at [tests/unit_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/unit_tests/test.sh).     

**Conventions**:
1. The unit tests for components are located within the main subdirectories of the components inside the `test` subdirectory. 
1. The file name of the unit test for a corresponding javascript module, say `abc.js` is `abcTest.js`.
The same convention has to be strictly followed.     
1. Mocha Chai along with Sinon are to be used for all unit tests.     

The below table highlights the main components and the path to their test files. All paths are relative to the main project directory.          

| Component Name | JS Filename | Unit Test File | 
| :-------- |:-------- | :-------------- |
| **Main Server (MS)** | [main_server/main_server.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/main_server.js) | [main_server/test/main_serverTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/test/main_serverTest.js) |
| **MS**/admin module | [main_server/admin.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/admin.js) | [main_server/test/adminTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/test/adminTest.js) |
| **MS**/DB module | [main_server/database.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/database.js) | [main_server/test/databaseTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/main_server/test/databaseTest.js) |
| **Load Balancer (LB)** | [load_balancer/load_balancer.js](https://github.com/AutolabJS/AutolabJS/blob/dev/load_balancer/load_balancer.js) | [load_balancer/test/load_balancerTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/load_balancer/test/load_balancerTest.js) |
| **LB**/status module | [load_balancer/status.js](https://github.com/AutolabJS/AutolabJS/blob/dev/load_balancer/status.js) | [load_balancer/test/statusTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/load_balancer/test/statusTest.js) |
| **Execution Node (EN)** | [execution_nodes/execute_node.js](https://github.com/AutolabJS/AutolabJS/blob/dev/execution_nodes/execute_node.js) | [execution_nodes/test/execute_nodeTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/execution_nodes/test/execute_nodeTest.js) |
| **util**/logger module | [util/logger.js](https://github.com/AutolabJS/AutolabJS/blob/dev/util/logger.js) | [util/test/loggerTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/util/test/loggerTest.js) |
|  **util**/environmentCheck module | [util/environmentCheck.js](https://github.com/AutolabJS/AutolabJS/blob/dev/util/environmentCheck.js) | [util/test/environmentCheckTest.js](https://github.com/AutolabJS/AutolabJS/blob/dev/util/test/environmentCheckTest.js) |

**Running Unit tests**:
1. Every component subdirectory has a `test.sh` file, which can be customized to run independent tests on the specific component.     
1. The current structure runs the code coverage on all unit test, while running unit tests with the help of [nyc](https://www.npmjs.com/package/nyc) and [codecov](https://www.npmjs.com/package/codecov).     
1. To run unit tests for a specific component, say `main server`, with coverage, we would do the following:
   1. Run the below command from the main project directory.     
      ```
        TEST_TYPE='UNIT' npm run coverage --silent --prefix main_server
      ```     
      This command would run the [coverage](https://github.com/AutolabJS/AutolabJS/blob/master/main_server/package.json#L9) script of the package.json file in the main_server directory.    
   1. The coverage script in turn, runs the test script in the package.json.     
      ```
        "coverage": "nyc --reporter=lcov --reporter=text-lcov -s npm test --silent && nyc report --reporter=lcov > coverage.lcov"
      ```     
   1. The test script now runs the `test.sh`, which runs the setup for the test, runs the test, and then the teardown 
      for the entire unit tests.
      ```
        "test": "bash test.sh"
      ```      
   1. The `test.sh` [script](https://github.com/AutolabJS/AutolabJS/blob/master/main_server/test.sh) then uses mocha to run the unit tests on `main_server.js`
   1. The lcov report is also generated  in the directory `main_server/coverage` at the end of the test, which is later collected.   

### Call graph

The call graph for running all the unit tests is shown below.

```
unit_tests/test.sh (runs all the unit tests)
  | uses
  |-------> environment.conf
  | runs
  |-------> load_balancer/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |               | runs
  |               |-------> load_balancer/test.sh
  |               |                  | runs
  |               |                  |-------> load_balancer/test/load_balancerTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> load_balancer/load_balancer.js
  |               |                  | runs
  |               |                  |-------> load_balancer/test/statusTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> load_balancer/status.js
  | runs               
  |-------> main_server/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |               | runs
  |               |-------> main_server/test.sh
  |               |                  | runs
  |               |                  |-------> main_server/test/main_serverTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> main_server/main_server.js
  |               |                  | runs
  |               |                  |-------> main_server/test/adminTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> main_server/admin.js
  |               |                  | runs
  |               |                  |-------> main_server/test/databaseTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> main_server/database.js
  |
  |-------> execution_nodes/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |               | runs
  |               |-------> execution_nodes/test.sh
  |               |                  | runs
  |               |                  |-------> execution_nodes/test/execute_nodeTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> execution_nodes/execute_node.js
  |
  |-------> util/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |               | runs
  |               |-------> util/test.sh
  |               |                  | runs
  |               |                  |-------> util/test/loggerTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> util/logger.js
  |               |                  | runs
  |               |                  |-------> util/test/environmentCheckTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> util/environmentCheck.js
```


## Functional Tests
Functional testing is primarily used to verify that a piece of software is providing the same output as required by the end-user.

The main file for running functional tests is located at [tests/functional_tests/autolab.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/functional_tests/autolab.sh).      
The [extract_run_test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/extract_run_test.sh) is rigged to emulate the behavior of Gitlab clone and evaluates the submission.

**Conventions**:
1. The functional tests use [BATS](https://www.npmjs.com/package/bats) testing module and shell scripts.
1. Every test category has its own `.bats` file. For example: [scoreboard.bats](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/functional_tests/scoreboard.bats).
1. All the tests are run in the `/tmp` directory.
1. A subdirectory is created for each subsection of tests in the `/tmp` directory.     
   For example: for running functional tests for `scoreboard`, we create a directory named `scoreboard`.      
   Hence, the temporary directory for `scoreboard` tests is `/tmp/scoreboard`.
1. The setup of a test copies the necessary files to/from the required location, and creates the necessary temporary 
   directory for the tests.
1. The teardown of a test reverses any change made during the test and deletes the temporary directory for the tests.
1. The submissions are created using the [submit.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/functional_tests/submit.js)
   script, which sends an evaluation request to the AutolabJS server.
1. The submission requests, which include the student solutions and the lab author solution is copied to the temporary 
   test directory from the directory [docs/examples](https://github.com/AutolabJS/AutolabJS/blob/dev/docs/examples). 
   Here, either of `unit_tests` or`io_tests` are copied during the setup phase of a test.
1. All additional data required for the tests are located in a subdirectory named `data`. 
   For example, data for `scoreboard` tests is located in `tests/functional_tests/data/scoreboard` directory.
1. Similarly, if any helper scripts are needed for a test, they are located in a directory called `helper_scripts`.
   For example, helper scripts for `scoreboard` tests is located in `tests/functional_tests/helper_scripts/scoreboard` directory.

**Running Functional tests**:
1. Functional tests can be run by a single script located at `tests/functional_tests/autolab.sh`.

### Call graph
The detailed call graph for functional tests is shown below.
 All filenames and paths are with respect to the `tests/functional_tests` directory.

```
autolab.sh (runs all the functional tests)
  | runs
  |-------> website_load.bats
  |              | uses
  |              |-------> data/website_load/index.html
  |              | uses
  |              |-------> data/website_load/admin.html
  |              | uses
  |              |-------> data/website_load/status.txt
  |              | uses
  |              |-------> data/website_load/js/userLogic.js
  |              | uses
  |              |-------> data/website_load/js/adminLogic.js
  |              | uses
  |              |-------> data/website_load/js/package.json
  |              | uses
  |              |-------> data/website_load/css/icon.css
  |              | uses
  |              |-------> data/website_load/css/style.css
  |              | uses
  |              |-------> helper_scripts/website_load/status_check.sh
  |
  | runs
  |-------> unit_tests.bats
  |              | uses
  |              |-------> data/unit_tests_example/c_unsupported.txt
  |              | uses
  |              |-------> data/unit_tests_example/test_result.txt
  |
  | runs
  |-------> io_tests.bats
  |              | uses
  |              |-------> data/io_tests_example/test_result.txt
  |
  | runs
  |-------> helper_scripts/scoreboard/scoreboard_test_setup.sh
  |
  | runs
  |-------> scoreboard.bats
  |              | uses
  |              |-------> data/scoreboard/15charID.json
  |              | uses
  |              |-------> data/scoreboard/20charID.json
  |              | uses
  |              |-------> data/scoreboard/30charID.json
  |              | uses
  |              |-------> data/scoreboard/BuyerMistake.java
  |              | uses
  |              |-------> data/scoreboard/empty.json
  |              | uses
  |              |-------> data/scoreboard/first_eval.json
  |              | uses
  |              |-------> data/scoreboard/second_eval.json
  |              | uses
  |              |-------> data/scoreboard/labs.json
  |              | uses
  |              |-------> data/scoreboard/savecode.sh
  |
  | runs
  |-------> helper_scripts/scoreboard/scoreboard_test_teardown.sh
  |
  | runs
  |-------> missing_files.bats
  |              | uses
  |              |-------> data/missing_files/author_student_repository.txt
  |              | uses
  |              |-------> data/missing_files/no_result_found.txt
  |              | uses
  |              |-------> data/scoreboard/no_test_info_found.txt
  | 
  | runs
  |-------> execution_node.bats
  |              | uses
  |              |-------> helper_scripts/execution_node/concurrent_eval.sh
  | 
  | runs
  |-------> evaluation_logs.bats
  |              | uses
  |              |-------> data/evaluation_logs/compilation_error.cpp
  |              | uses
  |              |-------> data/evaluation_logs/input1.txt
  |              | uses
  |              |-------> data/evaluation_logs/output1.txt
  |              | uses
  |              |-------> data/evaluation_logs/Solution_Compilation.java
  |              | uses
  |              |-------> data/evaluation_logs/Solution_Exception.java
  |              | uses
  |              |-------> data/evaluation_logs/test_info.txt
  |              | uses
  |              |-------> data/evaluation_logs/no_log.txt
  |              | uses
  |              |-------> data/evaluation_logs/log_greater_than_25.txt
  |              | uses
  |              |-------> data/evaluation_logs/log_greater_than_50.txt
  |              | uses
  |              |-------> data/evaluation_logs/shellOut_greater_than_25.txt
  |              | uses
  |              |-------> data/evaluation_logs/Test.sh
  |
  | runs
  |-------> socket_events.bats
  |
  | runs
  |-------> test.js
  |
```

## Deployment Tests
Deployment tests verify that once the software is installed, it is ready for use by the user.
 
The main file for running functional tests is located at [tests/deployment_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/test.sh).      
The `extract_run.sh` will be appropriately rigged to aid in the structure for deployment tests.     

**Conventions**:
1. The functional tests use [BATS](https://www.npmjs.com/package/bats) testing module and shell scripts.
1. Every test category has its own `.bats` file. For example: [execution-node.bats](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/execution-node.bats).
1. All the tests are run in the `/tmp` directory.
1. A subdirectory is created for each subsection of tests in the `/tmp` directory.     
   For example: for running functional tests for `execution-node`, we create a directory named `execution-node`.      
   Hence, the temporary directory for `execution-node` tests is `/tmp/execution-node`.
1. The setup of a test copies the necessary files to/from the required location, and creates the necessary temporary 
   directory for the tests.
1. The teardown of a test reverses any change made during the test and deletes the temporary directory for the tests.
1. The submissions are created using the [submit.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/functional_tests/submit.js)
1. The gitlab operations are handled by [gitlab.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/gitlab.js)
   script, which sends an evaluation request to the AutolabJS server.
1. The submission requests, which include the student solutions and the lab author solution is copied to the temporary 
   test directory from the directory [docs/examples](https://github.com/AutolabJS/AutolabJS/blob/dev/docs/examples). 
   Here, either of `unit_tests` or`io_tests` are copied during the setup phase of a test.
1. All additional data required for the tests are located in a subdirectory named `data`. 
   For example, data for `execution-node` tests would be located in `tests/deployment_tests/data/execution-node` directory.
1. Similarly, if any helper scripts are needed for a test, they are located in a directory called `helper_scripts`.
   For example, helper scripts for `execution-node` tests is located in `tests/deployment_tests/helper_scripts/execution-node` directory.

**Running deployment tests**:
1. Deployment tests can be run by a single script located at `tests/deployment_tests/test.sh`.

### Call graph

The detailed call graph for deployment tests is shown below.
 All filenames and paths are with respect to the `tests/deployment_tests` directory.


```
test.sh (runs all the deployment tests)
  |-------> package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |               |                  | runs
  |               |                  |-------> test/gitlabTest.js
  |               |                  |                  | tests
  |               |                  |                  |-------> gitlab.js

```

### Post-Install Checklist
The post install checklist is taken as a list of actions that should be successful after a new installation of AutolabJS. This is hence treated as the list of deployment tests.

The mapping for post install checklist
1. `DemoLabCheck`: 
      1. Create a lab author account on Gitlab. 
      2. Create few student accounts on Gitlab. The student code used will be the ones from `unit tests` and `io 
         tests`.
      3. The necessary files are committed to the respective repositories using [gitlab.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/gitlab.js). 
      4. The evaluations are run using the `submit.js` script.        
 
   `Checks Completed`:      
     - [x] Active demo lab setup on mainserver and on gitlab     
     - [x] Demo lab evaluation setup working for you and your students     

1. `GitLabChecks`: 
      1. Unit tests for `gitlab.js`     

   `Checks completed`:
     - [x] Students able to register, sign-in, and commit to gitlab

1. `ScoreboardChecks`:
     1. Scoreboard tests similar to functional tests      

   `Checks completed`:
     - [x] Scoreboard updated accordingly, when submission requests are made

1. `ContainerCheck`:
     1. Check working status of all the docker containers using `$sudo docker ps -a` and existence of `autolab-restart.sh` at the right location.     

   `Checks completed`:
     - [x] Healthy status of all the separate components

1. `WebsiteCheck`:
     1. Running of website load tests     

   `Checks completed`:
     - [x] Website up and running as expected
     - [x] Execution nodes status verified

1. `GitLab_EN_CloningCheck`:
     1. Cloning a test repo from all the execution nodes      

   `Checks completed`:
     - [x] All execution nodes are configured with Gitlab

1. `ContainerLocaleCheck`:
     1. Run an evaluation with special characters in the submission      

   `Checks completed`:
     - [x] Docker containers are up with utf-8 locale and do not fail for the submission

1. `ConcurrentEvaluationsCheck`:
     1. Submit concurrent evaluation requests to verify concurrency of execution. 
     2. This would be done with the `execution_node.bats` test module.     

   `Checks completed`:
     - [x] Concurrent submission requests are handled by different execution nodes and evaluations are parallel. 


1. `LoadCheck`:
     1. Submit concurrent evaluation requests to verify concurrency of execution. 
     2. This would be done with the `execution_node.bats` test module.     

   `Checks completed`:
     - [x] Concurrent submission requests are handled by different execution nodes and evaluations are parallel. 



## Refactoring functional tests

To summarize the above checks, modules that need to be common for functional and deployment tests would be:
1. unit_tests.bats
2. io_tests.bats
3. scoreboard.bats
4. website_load.bats
5. execution_node.bats

1. A separate directory `test_modules` will include all the test files that are deemed necessary for multiple types for test. In this case, for functional and deployment tests. This directory will be located at `tests/test_modules`.

1. The `install.sh` script will handle all the installation on travis. This will not be run for the deployment tests.

1. A package.json file if required will be present inside the subdirectories for different types of tests.

<br>