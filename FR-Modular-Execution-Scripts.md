The execution scripts usually placed in test_cases/ should be modular to minimize repetition. Also the standard parts of these scripts should be taken out of the lab_author's folder and placed permanently in execution_nodes/ code base. Having these scripts in user directory is leading to inconsistent and sometimes erratic experience for the instructor. More over, the amount of work needed to bootstrap the first lab of a course is too much for a novice instructor to bear.

At the same time, we don't want to lose the testing flexibility gained with having custom scripts in lab_author's directory. We should follow UNIX philosophy here to have sensible defaults for reducing the threshold of setting up a fresh lab. Whoever wishes to have full control over scripts gets it. We can control the configuration using a yaml config file at the top level of lab_author's repository.

Suggested repository structure for the lab_author is:
```
lab_author/lab_name
    author_solution/
    test_cases/
        checks/
        scripts/ (optional language-specific setup / compile / execute scripts; 
                  needed only if non-standard steps are used)
    test_info.txt
    config.yaml
```

The standard items such as language-specific drivers and scripts can be placed in evaluation sub-directory of execution_nodes/ directory.    
```
evaluation/
    execute.sh
    README.md
    unit_tests/
        drivers/   (language-specific drivers)
        README.md
        test_cases/
            scripts/ (language-specific setup / compile / execute scripts)
    io_tests/
        README.md
        test_cases/
            scripts/ (language-specific setup / compile / execute scripts)
```