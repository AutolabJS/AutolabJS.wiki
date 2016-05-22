# Procedure
* Push the testing code to GitLab in repository `lab_author/<lab_name>`
* After pushing the code, open the `labs.json` file in the main server.
* Add a new JSON entry in the Labs array which should be identical to this:  
`
   {
      "Lab_No": "1",
      "start_date": "2",
      "start_month": "4",
      "start_year": "2016",
      "start_hour": "3",
      "start_minute": "00",
      "end_date": "12",
      "end_month": "4",
      "end_year": "2016",
      "end_hour": "22",
      "end_minute": "00",
      "hard_date": "12",
      "hard_month": "4",
      "hard_year": "2016",
      "hard_hour": "23",
      "hard_minute": "10",
      "penalty": "10"
    }`

* Restart the web server.

#Writing Tests

* `execute.sh`, `Driver.java` should not be changed under any circumstances.
* `test_cases/`, `info_file.txt` should have the same format as followed in the files in the `Test` folder of this repository.
* Test only one class in each test case.
* While writing a test case i.e. in a class called `Test` in `test_cases/Test<test_no>.java` in function `public int test()`, check only for the correctness of a value and return the marks. All other cases will be handled by the framework.
* Add a new line corresponding to the test in `info_file.txt`. The first parameter is the test file, followed by the class to be tested and the timelimit in seconds. 
* The pushed code must have `author_solution/`, `test_cases/`, `Driver.java`, `execute.sh`, `info_file.txt` as in the `Test` folder of the repository.