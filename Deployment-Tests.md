
## Deployment Tests
Deployment tests verify that once the software is installed, it is ready for use by the user.
 
The main file for running functional tests is located at [tests/deployment_tests/test.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/test.sh).           

```
  tests/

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
```     
The files in test_modules are common to both deployment and functional tests. The same conventions and directory structure is to be used in both the directories.

**Conventions**:
1. The deployment tests use [BATS](https://www.npmjs.com/package/bats) testing module and shell scripts and can also use mocha chai sinon testing as well.
1. Every test category may or may not have its own `.bats` file. For example: [docker_locale.bats](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/bats/docker_locale.bats).
1. All the tests are run in the `/tmp` directory.
1. A subdirectory is created for each subsection of tests in the `/tmp` directory.     
   For example: for running functional tests for `docker_locale`, we create a directory named `docker_locale`.      
   Hence, the temporary directory for `docker_locale` tests is `/tmp/docker_locale`.
1. The setup of a test copies the necessary files to/from the required location, and creates the necessary 
   temporary directory for the tests. For example [docker locale check setup](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/helper_scripts/docker_locale/docker_locale_setup.sh)
1. The teardown of a test reverses any change made during the test and deletes the temporary directory for the 
   tests. For example [docker locale check teardown](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/helper_scripts/docker_locale/docker_locale_teardown.sh)
1. The submissions are created using the [submit.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/test_modules/submit.js)
1. The gitlab operations are handled by [gitlab.js](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/gitlab.js)
   script, which sends an evaluation request to the AutolabJS server.
1. The submission requests, which include the student solutions and the lab author solution is copied to the 
   temporary test directory from the directory [docs/examples](https://github.com/AutolabJS/AutolabJS/blob/dev/docs/examples). 
   Here, either of `unit_tests` or`io_tests` are copied during the setup phase of a test.
1. All additional data required for the tests are located in a subdirectory named `data`. 
   For example, data for `docker_locale` tests would be located in `tests/deployment_tests/data/docker_locale` 
   directory.
1. Similarly, if any helper scripts are needed for a test, they are located in a directory called `helper_scripts`.
   For example, helper scripts for `docker_locale` tests is located in `tests/deployment_tests/helper_scripts/docker_locale` directory.


**Writing a new deployment test**
1. Firstly, follow all the conventions above.
1. Have a look at writing tests for [BATS](https://github.com/sstephenson/bats)
1. If you have a bats test file, follow this step. In case you only have a shell script as a test file go to step  
   6. To start with, say you have a file named `abc.bats`, which has the tests for of `abc` functionality.
1. We put this file in the directory, `tests/deployment_tests/bats/` directory. Hence we now have a file at
   `tests/deployment_tests/bats/abc.bats`.
1. Write a shell script that calls this bats file. All the setup before running the bats tests should be done in 
   this shell script before running the bats test. Remember, if the setup changes anything, the same must be 
   reversed back in the teardown section, i.e. after calling the bats script.
1. To call the bats script, use the following command:
   > $BATS abc.bats          

   Here, $BATS is already declared as an environment variable. 
1. Place this shell script in the shell directory, with the name `abc.sh`. Remember, the filename for bats file 
   and shell script file, along with the directory names for the data and helper_scripts should be same.
   Hence we now have a file at `tests/functional_tests/shell/abc.sh`.
1. The test_runner `test.sh` at `tests/deployment_tests/test.sh` will automatically discover this file and run the test.
 

The following diagram summarizes the above explanation, regarding the placement of files and also gives an existing example for the same.

```
deployment_tests
|
|--------> bats
|          |--------> abc.bats
|--------> shell
|          |--------> abc.sh
|--------> data
|          |--------> abc
|          |           |--------> {data files for tests for abc module}
|--------> helper_scripts
|          |--------> abc
|          |           |--------> abc_setup.sh
|          |           |--------> abc_teardown.sh
|          |           |--------> {other helper_scripts for tests for abc module}
```


An example of this structure is: docker locale tests.

Shell File -> [tests/deployment_tests/shell/docker_locale.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/shell/docker_locale.sh)     

Bats File -> [tests/deployment_tests/bats/docker_locale.bats](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/bats/docker_locale.bats)     

Setup -> [tests/deployment_tests/helper_scripts/docker_locale/docker_locale_setup.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/helper_scripts/docker_locale/docker_locale_setup.sh)     

Teardown -> [tests/deployment_tests/helper_scripts/docker_locale/docker_locale_teardown.sh](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/helper_scripts/docker_locale/docker_locale_teardown.sh)     

Helper Scripts Directory -> [tests/deployment_tests/helper_scripts/docker_locale](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/helper_scripts/docker_locale)     

Data Directory -> [tests/deployment_tests/data/docker_locale](https://github.com/AutolabJS/AutolabJS/blob/dev/tests/deployment_tests/data/docker_locale)      


**Running deployment tests**:
1. Deployment tests can be run by a single script located at `tests/deployment_tests/test.sh`.   
   It can also be run using the below command from the AutolabJS home directory.
   > TEST_TYPE="deployment_tests" bash tests/test_runner.sh     


### Call graph

The detailed call graph for deployment tests is shown below.
 All filenames and paths are with respect to the AutolabJS home directory directory.
```
tests/deployment_tests/test.sh (runs all the deployment tests)
  | uses
  |-------> tests/deployment_tests/env.conf
  |
  | creates
  |-------> backup/ {to backup the files changed during the tests}
  |         | stores
  |         |-------> deploy/configs/main_server/labs.json
  |
  | runs
  |-------> {discovers tests in deployment_tests/shell/ directory and runs them}
  |
  | uses
  |-------> tests/deployment_tests/package.json {installs the necessary npm packages}
  |
  | runs
  |-------> tests/test_modules/init.sh {installs the necessary dependencies in test_modules directory}
  |         | uses
  |         |-------> tests/test_modules/package.json 
  |
  | runs
  |-------> tests/deployment_tests/helper_scripts/setup.sh {setup needed for the tests}
  |
  | runs
  |-------> tests/deployment_tests/helper_scripts/cleanup.sh {revert any changes made by the tests}
  |
```     

The tests discovered by `deployment_tests/test.sh` shell script are as follows.
```
tests/deployment_tests/test.sh (runs all the deployment tests)
  | runs
  |-------> tests/deployment_tests/shell/concurrent_eval.sh
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/concurrent_eval/concurrent_eval_setup.sh
  |         |         | uses
  |         |         |-------> docs/examples/unit_tests/*
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/create_user.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/setup_project.sh
  |         | runs
  |         |-------> tests/test_modules/bats/execution_node.bats
  |         |         | uses
  |         |         |-------> tests/test_modules/helper_scripts/execution_node/concurrent_eval.sh
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/concurrent_eval/concurrent_eval_teardown.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/delete_user.sh
  |
  | runs
  |-------> tests/deployment_tests/shell/container_checks.sh
  |         | uses
  |         |-------> tests/deployment_tests/bats/container.bats
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/container/restart_script_check.sh
  |         | creates
  |         |-------> tests/deployment_tests/shell/container_status.txt
  |         |          (deleted at the end of test)
  |
  | runs
  |-------> tests/deployment_tests/shell/demo_lab.sh
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/demo_lab/gitlab_setup.sh
  |         |         | uses
  |         |         |-------> docs/examples/unit_tests/*
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/create_user.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/setup_project.sh
  |         | runs
  |         |-------> tests/test_modules/bats/unit_tests.bats
  |         |         | uses
  |         |         |-------> tests/test_modules/data/unit_tests/c_unsupported.txt
  |         |         | uses
  |         |         |-------> tests/test_modules/data/unit_tests/test_result.txt
  |         | runs
  |         |-------> tests/test_modules/bats/io_tests.bats
  |         |         | uses
  |         |         |-------> tests/test_modules/data/io_tests/test_result.txt
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/demo_lab/gitlab_teardown.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/delete_user.sh
  |
  | runs
  |-------> tests/deployment_tests/shell/docker_locale.sh
  |         | uses
  |         |-------> tests/deployment_tests/bats/docker_locale.bats
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/docker_locale/docker_locale_setup.sh
  |         |         |         |uses
  |         |         |         |-------> docs/examples/unit_tests/*
  |         |         |         |uses
  |         |         |         |-------> tests/deployment_tests/helper_scripts/create_user.sh
  |         |         |         |uses
  |         |         |         |-------> tests/deployment_tests/helper_scripts/setup_project.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/docker_locale/docker_locale_teardown.sh
  |         |         |         | uses
  |         |         |         |-------> tests/deployment_tests/helper_scripts/delete_user.sh
  |
  | runs
  |-------> tests/deployment_tests/shell/gitlab_en.sh
  |         | uses
  |         |-------> tests/deployment_tests/bats/gitlab_en.bats
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/gitlab_en/execute.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/create_user.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/setup_project.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/delete_user.sh
  |
  | runs
  |-------> tests/deployment_tests/shell/gitlab.sh
  |         | uses
  |         |-------> docs/examples/unit_tests/student_solution/java/*
  |         | runs
  |         |-------> tests/deployment_tests/package.json
  |         |         | runs
  |         |         |-------> tests/deployment_tests/test/gitlabTest.js
  |         |         |         | uses
  |         |         |         |-------> tests/deployment_tests/gitlab.js
  |
  | runs
  |-------> tests/deployment_tests/shell/scoreboard.sh
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/scoreboard/scoreboard_test_setup.sh
  |         |         |uses
  |         |         |-------> docs/examples/unit_tests/*
  |         |         |uses
  |         |         |-------> tests/deployment_tests/helper_scripts/create_user.sh
  |         |         |uses
  |         |         |-------> tests/deployment_tests/helper_scripts/setup_project.sh
  |         |         |uses
  |         |         |-------> tests/test_modules/helper_scripts/scoreboard/scoreboard_test_setup.sh
  |         | runs
  |         |-------> tests/deployment_tests/helper_scripts/scoreboard/scoreboard_test_teardown.sh
  |         |         | uses
  |         |         |-------> tests/deployment_tests/helper_scripts/delete_user.sh
  |         |         | uses
  |         |         |-------> tests/test_modules/helper_scripts/scoreboard/scoreboard_test_teardown.sh
  |         | runs
  |         |-------> tests/test_modules/bats/scoreboard.bats
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/15charID.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/20charID.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/30charID.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/BuyerMistake.cpp
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/empty.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/first_eval.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/second_eval.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/labs.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/scoreboard/savecode.sh
  |
  | runs
  |-------> tests/deployment_tests/shell/website_load.sh
  |         | runs
  |         |-------> tests/test_modules/bats/website_load.bats
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/index.html
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/admin.html
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/status.txt
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/js/userLogic.js
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/js/adminLogic.js
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/js/package.json
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/css/icon.css
  |         |         | uses
  |         |         |-------> tests/test_modules/data/website_load/css/style.css
  |         |         | uses
  |         |         |-------> tests/test_modules/helper_scripts/website_load/status_check.sh

```
