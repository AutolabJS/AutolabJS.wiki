The display of logs to user after an evaluation. We can make the following choices.

| Instructor Preference | mode for logs |
|-------- |:----------:|
| No logs |  disable |
| Return compilation and run-time errors |  tools |
| Return program output |  output |
| Return stack trace log |  strace |

All the above listed modes except disable mode are disjoint. Thus the modes such as tools / output / strace can be combined to provide more complete logs.    

Most likely, the choice and comprehensiveness of logs returned is a technical, local decision made by the instructor. Hence, there should be a support for all modes. The logs mode option selected by the instructor during lab setup is respected after the program execution. The main server uses labs.json to pick chosen log settings and insert the same into evaluation request json. The settings are passed on by the load balancer to the execution node. The execution node returns logs as per the setting.