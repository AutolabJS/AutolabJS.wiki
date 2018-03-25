## Unit Tests
Unit testing is a testing method by which functionality and operation of individual units of source code are tested to determine whether they are fit for use.

The main file for running all unit test is located at [tests/unit_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/unit_tests/test.sh).     

**Conventions**:
1. The unit tests for components are located within the main subdirectories of the components inside the `test` subdirectory. 
1. The file name of the unit test for a corresponding javascript module, say `abc.js` is `abcTest.js`.
The same convention has to be strictly followed.     
1. Mocha Chai along with Sinon are to be used for all unit tests.     

**Writing a new unit test**
1. Firstly, follow all the conventions described above.
1. To start with, say you want to write a unit test using Mocha, Chai and Sinon, for component `xyz.js` located in 
   directory `abc/`. 
1. We then create a directory named `test` inside `abc/` directory. We now have the test directory at `abc/test/`.
1. Now we make a file named `xyzTest.js` in the `test` directory created above. Hence we would have the file 
   located at `abc/test/xyzTest.js`. 
1. All the tests written should be in the file `xyzTest.js`.  
1. Now that we have added the test, we now add this newly added test, to be run automatically by the `test.sh` 
   script at `tests/unit_tests/test.sh`. 
1. In the file, `tests/unit_tests/env.conf`, locate the two array by the name `COMPONENTS` and `PREFIX`.
1. In the `COMPONENTS` array, add an entry with the name of the component. Say `xyz`.
1. The `PREFIX` array is an associative array. Add another entry with the name `[xyz]` and the value of this 
   should be the relative path of the `abc` directory from the AutolabJS directory. For example, if we created 
   the `abc` directory in the path `path_to_autolabjs_parent_directory/AutolabJS/abc` then the prefix array should   
   have a new entry of the form     

   > [xyz]="abc"

1. Create the `test.sh` file using the pattern from `main_server/test.sh`. All the setup before running the unit 
   test should be done in the `case "UNIT"` before calling 
   > mocha -u bdd -R spec ./test/     

   Remember, if the setup changes anything, the same must be reversed back in the teardown section, i.e. after 
   calling the mocha script.         
1. Finally, in the `package.json` file for `xyz.js`, which will be included in the `abc/` directory will have a 
   `test` object in the `scripts` section. The file should contain the following lines:
   ```
     "scripts": {
     "test": "bash test.sh",
     "coverage": "nyc --reporter=lcov --reporter=text-lcov -s npm test --silent && nyc report --reporter=lcov > coverage.lcov"
     },
   ``` 
The final directory structure would be as follows:
 
```
abc/
|--------> xyz.js {module to be tested}
|--------> test/
|          |--------> xyzTest.js {unit tests of the xyz module}
|          |--------> test.sh {runner script for all type of component specific tests}
|--------> package.json {contains the test, and coverage scripts running command in the scripts section}
|--------> other files
```     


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


All these tests can be run using the below command from the AutolabJS home directory.
   > TEST_TYPE="unit_tests" bash tests/test_runner.sh

### Call graph

The call graph for running all the unit tests is shown below.

```
unit_tests/test.sh (runs all the unit tests)
  | uses
  |-------> tests/unit_tests/env.conf
  | runs
  |-------> load_balancer/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |         | runs
  |         |-------> load_balancer/test/test.sh
  |         |         | runs
  |         |         |-------> load_balancer/test/load_balancerTest.js
  |         |         |         | tests
  |         |         |         |-------> load_balancer/load_balancer.js
  |         |         | runs
  |         |         |-------> load_balancer/test/statusTest.js
  |         |         |         | tests
  |         |         |         |-------> load_balancer/status.js
  | runs               
  |-------> main_server/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |         | runs
  |         |-------> main_server/test/test.sh
  |         |         | runs
  |         |         |-------> main_server/test/main_serverTest.js
  |         |         |         | tests
  |         |         |         |-------> main_server/main_server.js
  |         |         | runs
  |         |         |-------> main_server/test/adminTest.js
  |         |         |         | tests
  |         |         |         |-------> main_server/admin.js
  |         |         | runs
  |         |         |-------> main_server/test/databaseTest.js
  |         |         |         | tests
  |         |         |         |-------> main_server/database.js
  |
  |-------> execution_nodes/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |         | runs
  |         |-------> execution_nodes/test/test.sh
  |         |         | runs
  |         |         |-------> execution_nodes/test/execute_nodeTest.js
  |         |         |         | tests
  |         |         |         |-------> execution_nodes/execute_node.js
  |
  |-------> util/package.json (TEST_TYPE='UNIT' npm run coverage --silent)
  |         | runs
  |         |-------> util/test/test.sh
  |         |         | runs
  |         |         |-------> util/test/loggerTest.js
  |         |         |         | tests
  |         |         |         |-------> util/logger.js
  |         |         | runs
  |         |         |-------> util/test/environmentCheckTest.js
  |         |         |         | tests
  |         |         |         |-------> util/environmentCheck.js
```
