The desirable features for the AutoLab software are listed below in the descending order of priority.    

1. Automated option to uninstall AutoLab. This would ideally be an ansible package.    
1. Single script for start/stop/restart the Autolab components on all machines.    
1. Unit, integration, functional and load tests for autolab components.    
1. Log support with various log-levels using [winston library](https://github.com/winstonjs/winston).
1. Automated update script. The script would have option to uninstall AutoLab as well. Again, this would ideally be a deb package.    
1. Have a separate module to detect and mitigate DoS attacks. This module acts as a application firewall for the AutoLab web application. Any DoS protection module must review the best practices of application firewalls. One of the requirements here would be to translate high-level administrator directives to low-level packet-level firewall filter rules.        
1. Refactor the execution.sh script into template approach. Provide a webpage to administrator for composing changing parts of the execution.sh. The newly created execution.sh gets committed to the lab_author/lab# repository. By default, support unit testing strategy. We may also think about migration scripts in execution nodes to a javascript/python environment.
1. Script to initialize course, instructor, students and projects for a course. The script can use GitLab API to complete this step.    
1. Subject submission to plagiarism check using [jplag](https://github.com/jplag/jplag).
1. Security audit of the application.
1. Integrate [GitLab runner](https://about.gitlab.com/gitlab-ci/) to replace the execution nodes.    
1. Provide support for different testing strategies using testing libraries like JUnit, Mockito and Cucumber.    
1. Right now, each test requires separate compilation and run. If all tests belong to JUnit, we can use/refactor [JUnit](https://github.com/junit-team/junit) and [JUnitParams](https://github.com/Pragmatists/JUnitParams) to complete testing much more quickly. See JUnit runners, theories and results classes/packages. They are enormously helpful in cutting down the Java testing time by at least 80%.
1. Provide support for multiple programming languages. Next languages to be supported are **C** / **CPP** .    
1. Select an architecture (either MVC) or microservices and refactor the code appropriately. Before refactoring the architecture, select appropriate ER model for the database and move to a lighter, scalable database than MySQL. While doing this, we need to keep in mind the need to distribute the execution node to the student. We also need to think about the possibility of refactoring load balancer into two sub-components: one is load balancer which can be taken care of by HAProxy and other is the controller which is application specific.
1. Producing a signed and verifiable run-time tests for each lab would be of enormous use. In an ideal case, student / execution agent on the students' laptop should be able to download a signed jar file, securely execute the tests and export the results back to server.

# Date -- 10 August 2016     
## High priority bug fixes and enchancements-      
1. Automatic execution of main_server.js,load_balancer.js and execution_nodes.js when the container runs (by altering the init.d file).   
1. Prevent concurrent submissions of the same code (Issue #19).       
      
## Low priority bug fixes and enchancements-    
1. NodeJS wrapper to create new course and get course details from the lab author.       
1. On-commit evaluations (using Gitlab Webhooks / Gitlab Runners).      
1. After revaluation, storing the revaluation scores in the database and displaying the same on the scoreboard.    
1. Use Grunt with Jenkins to automate the build process.      
1. Write unit tests using mocha for Autolab.      
1. Prevent repeated submissions of the same code.      
1. Keep track of autolab services using [ELK Stack](http://logz.io/learn/complete-guide-elk-stack/).
1. Package the application with a Vagrant box.  I think we can complement either of the approaches with a Vagrant template. The idea would be to give a Vagrant template similar to [Didit](https://github.com/maxg/didit) project, and let Ansible/Python packaging installer run inside the Vagrant VM. All the containers we are spawning can run in the Vagrant box. Since, we preallocate the memory to a vagrant virtualbox, all the containers get dedicated memory as well.
1. Refactor load balancer as suggested in [this](https://github.com/prasadtalasila/JavaAutolab/issues/35) issue.
1. Refactor view part of web application using react and redux libraries.

##one-step submission in autolab

Submission script does the following:

1. caches the credentials of the user
1. commits local changes with user provided commit message
1. commits to remote repository using multiple remotes feature of git
1. executes ajax request to webapp front end for evaluation
1. execution node pulls commit from gitlab and evaluates
1. score and logs are committed to eval/ directory of gitlab repo
1. latest commit is pulled from gitlab remote; thus logs become available to user
1. ajax reply is shown to user in nice format




# Date -- 1 September 2016     
Following are a few articles discussing the pros and cons of AJAX and Nodejs Socket.io .      
1. https://dzone.com/articles/nodejs-speed-dilemma-ajax-or     
2. https://www.quora.com/Is-Socket-IO-more-scalable-than-AJAX      
3. http://stackoverflow.com/questions/7193033/nodejs-ajax-vs-socket-io-pros-and-cons       