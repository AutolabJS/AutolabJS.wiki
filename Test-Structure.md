This page explains the overall test structure followed in AutolabJS project, i.e. the order of component startup and destruction in the testing structure. For general conventions on JavaScript testing, please see [Testing in Javascript](https://github.com/AutolabJS/autolabcli/wiki/Testing-in-JavaScript) series.      

## Test Structure
The test structure for AutolabJS is as follows:
```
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

```     

### Call graph
(a Graphviz-based call graph with dot file embedded in the wiki page)


## Unit Tests

The main file for running all unit test is located at [tests/unit_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/unit_tests/test.sh).     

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

Every component subdirectory has a `test.sh` file, which can be customised to run any independent tests on the specific component.     

The current structure runs the code coverage on all unit test with the help of [nyc](https://www.npmjs.com/package/nyc) and [codecov](https://www.npmjs.com/package/codecov).     

### Call graph
(a Graphviz-based call graph with dot file embedded in the wiki page)


## Functional Tests

The main file for running functional tests is located at [tests/functional_tests/autolab.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/functional_tests/autolab.sh).      
The [extract_run_test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/extract_run_test.sh) is rigged to emulate the behavior of Gitlab clone and evaluates the submission.

1. The functional tests use [BATS](https://www.npmjs.com/package/bats) testing module.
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
1. All additional data required for the tests are located in a subdirectory named `data`. Here another subdirectory, 
   with the same name as the subdirectory in the temporary test directory holds all the additional data. 
   For example, data for `scoreboard` tests is located in `data/scoreboard` directory.
1. Similarly, if any helper scripts are needed for a test, they are located in a directory called `helper_scripts`.

### Call graph
(a Graphviz-based call graph with dot file embedded in the wiki page)


## Deployment Tests

The main file for running functional tests is located at [tests/deployment_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/test.sh).      
The `extract_run.sh` will be appropriately rigged to aid in the structure for deployment tests.     
All the remaining conventions followed in functional tests are also followed for deployment tests.

### Call graph
(a Graphviz-based call graph with dot file embedded in the wiki page)


### Post-Install Checklist

The mapping for post install checklist
1. `Test`: 
      1. Create a lab author account on Gitlab. 
      2. Create few student accounts on Gitlab. The student code used will be the ones from `unit tests` and `io 
         tests`.
      3. The necessary files are committed to the respective repositories using [gitlab.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/gitlab.js). 
      4. The evaluations are run using the `submit.js` script.        
 
   `Checks Completed`:      
     - [x] Active demo lab setup on mainserver and on gitlab     
     - [x] Demo lab evaluation setup working for you and your students     

1. `Test`: 
      1. Unit tests for `gitlab.js`     

   `Checks completed`:
     - [x] Students able to register, sign-in, and commit to gitlab

1. `Test`:
     1. Scoreboard tests similar to functional tests      

   `Checks completed`:
     - [x] Scoreboard updated accordingly, when submission requests are made

1. `Test`:
     1. Check working status of all the docker containers using `$sudo docker ps -a` and existence of `autolab-restart.sh` at the right location.     

   `Checks completed`:
     - [x] Healthy status of all the separate components

1. `Test`:
     1. Running of website load tests     

   `Checks completed`:
     - [x] Website up and running as expected
     - [x] Execution nodes status verified

1. `Test`:
     1. Cloning a test repo from all the execution nodes      

   `Checks completed`:
     - [x] All execution nodes are configured with Gitlab

1. `Test`:
     1. Run an evaluation with special characters in the submission      

   `Checks completed`:
     - [x] Docker containers are up with utf-8 locale and do not fail for the submission

1. `Test`:
     1. Submit concurrent evaluation requests to verify concurrency of execution. 
     2. This would be done with the `execution_node.bats` test module.     

   `Checks completed`:
     - [x] Concurrent submission requests are handled by different execution nodes and evaluations are parallel. 



## Refactoring functional tests

1. A separate directory `test_modules` will include all the test files that are deemed necessary for multiple types for test. In this case, for functional and deployment tests. This directory will be located at `tests/test_modules`.

1. The `install.sh` script will handle all the installation on travis. This will not be run for the deployment tests.

1. A package.json file if required will be present inside the subdirectories for different types of tests.

<br>

To summarize the above tests, modules that need to be common for functional and deployment tests would be:
1. unit_tests.bats
2. io_tests.bats
3. scoreboard.bats
4. website_load.bats
5. execution_node.bats

