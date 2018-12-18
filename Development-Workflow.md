This page describes the suggested development workflow for future developers of AutolabJS.

## Operating System
The installation steps have been tested and verified on Ubuntu. Packages from **apt** and **pip** are installed during the installation process, and **Bash** is used heavily. If you plan to stick with any other operating system, do make your necessary arrangements.

## Code Editing
Sublime, Atom, VSCode are popular code editors you can use. There is no hard bound on the type of IDE you wish to use but you can make use of popular linting tools and plugins in the IDE's like ESLint to stick to the conventions of the project.

## Code Quality
We use ESLint for maintaining code quality of JavaScript files and ShellCheck for Bash scripts.
These checks are also performed by [CodeClimate](https://codeclimate.com/github/AutolabJS/AutolabJS/) to ensure the best possible quality of code to add to our project. 

While any new issues introduced in your code would be shown in the PR page itself, (see example [here](https://github.com/AutolabJS/AutolabJS/pull/275)), to address any specific issue, you can visit the [Issues](https://codeclimate.com/github/AutolabJS/AutolabJS/issues) or [Code](https://codeclimate.com/github/AutolabJS/AutolabJS/code) section of the CodeClimate page.  

It is highly recommended that any code you add does not introduce new quality issues. If they are introduced, they should be fixed immediately using the appropriate suggestions from CodeClimate, or in worst case, adding a ignore flag.(**To be used with caution**)

Note: The shellcheck version we use, is the [bats](https://github.com/koalaman/shellcheck/tree/bats) branch of shellcheck. This is to ensure that shellcheck doesn't result in unnecessary errors in our bats testing files. Installation procedure for the same can be found [here](https://github.com/koalaman/shellcheck#compiling-from-source). 

## Continous Integration and Code Coverage
We use [Travis-CI](https://travis-ci.org/AutolabJS/AutolabJS) for testing our new builds and [CodeCov](https://codecov.io/gh/AutolabJS/AutolabJS) to maintain the code coverage of the project. 

Note: A new PR should have a passing build and the coverage should not drop.

## Getting Started

Remember that every commit should be meaningful and satisfies the requirements. Have a look at the [contribution guide](https://github.com/AutolabJS/AutolabJS/blob/master/CONTRIBUTING.md). 

Remember to adhere to the [coding standards](https://github.com/AutolabJS/AutolabJS/wiki/Coding-Standards).
and follow the [code of conduct](https://github.com/AutolabJS/AutolabJS/blob/master/CODE_OF_CONDUCT.md). We use [Fork, branch and PR](https://www.gun.io/blog/how-to-github-fork-branch-and-pull-request) model of code development.

To give a brief overview of how to start you can start, you can follow the steps below in the given order: 

1. You can fork the [AutolabJS](https://github.com/AutolabJS/AutolabJS) repository into your namespace.
1. You can clone the repository using the command

    ```shell
    git clone https://github.com/<yourgithubusername>/AutolabJS.git
    ```
    Note: All the new work has to be done on the **dev** branch unless a specific branch is decided by the team. No PR's are to be made directly to the **master** branch. 

1. You can checkout **dev** branch as a feature branch to indicate the feature / improvement you wish to add to the project.       
    ```shell
    cd AutolabJS
    git checkout dev
    git checkout -b <feature-name>
    ```

1. You can follow the [single machine installation procedure](https://github.com/AutolabJS/AutolabJS/wiki/v0.4.0-Deployment-on-Single-Machine) and install AutolabJS on your system first. 

1. Alternatively, to start working without installation, you can open the    
   AutolabJS directory using your preferred IDE.  

1. Once you are done making the changes to the code base, you can first review your changes using the command
    ```shell
    git status
    ```

    and then add the code to the commit using the command
    ```shell
    git add --all *
    ```

1. You can then commit the changes using the command
    ```shell
    git commit -m <commit message>
    ```
    Make sure to have a meaningful `commit message`. Please see [this article](https://chris.beams.io/posts/git-commit/) on writing good commit messages.

1. Finally you can push the commit to GitHub using the command 
    ```shell
    git push origin <feature-name> 
    ``` 
    where `branch name` is name of your local branch.

1. You can then create a PR and after the review and subject to the status of all the tests, your PR can be merged.

## Testing

Various test suites have been set up for AutolabJS which can be observed [here](https://github.com/AutolabJS/AutolabJS/wiki/Test-Structure).

Separate pages for writing and running new tests, (see pages [1](https://github.com/AutolabJS/AutolabJS/wiki/Unit-Tests), [2](https://github.com/AutolabJS/AutolabJS/wiki/Unit-Tests), [3](https://github.com/AutolabJS/AutolabJS/wiki/Deployment-Tests), [4](https://github.com/AutolabJS/AutolabJS/wiki/Running-Deployment-Tests)) have been created for your reference.   
