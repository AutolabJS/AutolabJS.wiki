The desirable features for the AutoLab software are listed below in the descending order of priority.    

1. Single script for start/stop/restart the Autolab components on all machines. [CS50 approach](https://github.com/cs50/server/blob/master/Makefile) approach is not as flexible as shell script. We will use shell script for doing this.       
1. Add _time of submission_ column to scoreboard.      
1. Provision for explicit specification of author solutions repository. See [issue #46](https://github.com/prasadtalasila/JavaAutolab/issues/46).
1. Use ORM module in load balancer to interact with DB. A good use of ORM module would also protect the software against SQL injection attacks. See [Sequelize.js](http://docs.sequelizejs.com/en/v3/).
1. Log support with various log-levels using [winston library](https://github.com/winstonjs/winston).
1. Provision for environment variables where ever needed. No hard coding of filenames. Even magic constants, if any, will become environment variables.
1. Automated update script. Again, this would ideally be an Ansible package.
1. _commit hash_ column in scoreboard. The scoreboard would also have title showing the lab name.
1. Document source code using [jsdoc](http://usejsdoc.org/).
1. Refactor the execution.sh script into template approach. Provide a webpage to administrator for composing changing parts of the execution.sh. The newly created execution.sh gets committed to the lab_author/lab# repository. By default, support unit testing strategy. We may also think about migration scripts in execution nodes to a javascript/python environment.
1. Refactor load balancer into two sub-components. One is responsible for communication with other components. Another one is responsible for scheduling and dynamic provisioning of execution nodes. [See issue #35](https://github.com/prasadtalasila/JavaAutolab/issues/35).
1. Change the encryption library to libsodium (NaCl). All communication between web application / load balancer / execution nodes must be using symmetric session key.
1. Script to initialize course, instructor, students and projects for a course. The script can use GitLab API to complete this step.    
1. Add valid SSL certificates from [letsencrypt](https://letsencrypt.org/).    
1. The email integration can make the GitLab setup work better. Please see the documentation [here](http://docs.gitlab.com/omnibus/settings/smtp.html).    
1. Subnet access control restriction for each lab.    
1. Access logs at one place for both web application / client front end and gitlab.    
1. Subject submission to plagiarism check using [jplag](https://github.com/jplag/jplag).
1. Have a separate module to detect and mitigate DoS attacks. This module acts as a application firewall for the AutoLab web application. Any DoS protection module must review the best practices of application firewalls. One of the requirements here would be to translate high-level administrator directives to low-level packet-level firewall filter rules.        
1. Security audit of the application.
1. Provide support for different testing strategies using testing libraries like JUnit, Mockito and Cucumber.    
1. Right now, each test requires separate compilation and run. If all tests belong to JUnit, we can use/refactor [JUnit](https://github.com/junit-team/junit) and [JUnitParams](https://github.com/Pragmatists/JUnitParams) to complete testing much more quickly. See JUnit runners, theories and results classes/packages. They are enormously helpful in cutting down the Java testing time by at least 80%.
1. Select an architecture (either MVC) or microservices and refactor the code appropriately. Before refactoring the architecture, select appropriate ER model for the database and move to a lighter, scalable database than MySQL. While doing this, we need to keep in mind the need to distribute the execution node to the student. We also need to think about the possibility of refactoring load balancer into two sub-components: one is load balancer which can be taken care of by HAProxy and other is the controller which is application specific.
1. An *orchestrator/agent* component in a computer that runs execution nodes. The orchestrator can create / start / stop / destroy the execution nodes on demand from load balancer.
1. A portable *orchestrator/agent* component put on a live Linux distribution with a ready to run status. The security requirements must still be satisfied.    
1. Hacker Rank compatibility mode: the instructor only provides input and output files. The instructor does not have to write the language-specific test scripts.    


# Date -- 10 August 2016     
## High priority bug fixes and enchancements-      
1. Automatic execution of main_server.js,load_balancer.js and execution_nodes.js when the container runs (by altering the init.d file).   
1. Prevent concurrent submissions of the same code (Issue #19).       
      
## Low priority bug fixes and enhancements-    
1. NodeJS wrapper to complete the initial configuration at install time. Moodle installation setup is a good example to emulate here.           
1. On-commit evaluations from command-line using one-step submission script.      
1. After revaluation, storing the revaluation scores in the database and displaying the same on the scoreboard.    
1. Prevent repeated submissions of the same code.      
1. Keep track of autolab services using [ELK Stack](http://logz.io/learn/complete-guide-elk-stack/).
1. Package the application with a Vagrant box.  I think we can complement either of the approaches with a Vagrant template. The idea would be to give a Vagrant template similar to [Didit](https://github.com/maxg/didit) project, and let Ansible/Python packaging installer run inside the Vagrant VM. All the containers we are spawning can run in the Vagrant box. Since, we preallocate the memory to a vagrant virtualbox, all the containers get dedicated memory as well.    
1. Refactor load balancer as suggested in [this](https://github.com/prasadtalasila/JavaAutolab/issues/35) issue.    
1. Refactor view part of web application using react and redux libraries.    
1. Integrate [GitHub classroom](https://classroom.github.com/) into the web application part of Autolab.    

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

####references####
CS50 approach - [Ruby RPM](http://mirror.cs50.net/submit50/), [Shell script](https://github.com/cs50/submit50)    
[Similar work](https://www.sitepoint.com/javascript-command-line-interface-cli-node-js/) by Lukas White    


# Date -- 1 September 2016     
Following are a few articles discussing the pros and cons of AJAX and Nodejs Socket.io .      
1. https://dzone.com/articles/nodejs-speed-dilemma-ajax-or     
2. https://www.quora.com/Is-Socket-IO-more-scalable-than-AJAX      
3. http://stackoverflow.com/questions/7193033/nodejs-ajax-vs-socket-io-pros-and-cons       