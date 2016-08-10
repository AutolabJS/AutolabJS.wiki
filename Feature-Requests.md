The desirable features for the AutoLab software are listed below in the descending order of priority.    

1. Automated installation script. The script would have option to uninstall AutoLab as well.    
1. Single script for start/stop/restart the Autolab components on all machines.    
1. Script to initialize course, instructor, students and projects for a course. The script can use GitLab API to complete this step.    
1. Have a separate module to detect and mitigate DoS attacks. This module acts as a application firewall for the AutoLab web application.    
1. Integrate [GitLab runner](https://about.gitlab.com/gitlab-ci/) to replace the execution nodes.    
1. Provide support for Integration tests.    
1. Provide support for multiple programming languages. Next language to be supported is **C**.    


# Date -- 10 August 2016     
## High priority bug fixes and enchancements-      
1. Automatic execution of main_server.js,load_balancer.js and execution_nodes.js when the container runs (by altering the init.d file).   
1. Alter the timezone of the docker container to match that of the host OS.    
1. Prevent concurrent submissions of the same code (Issue #19).       
      
## Low priority bug fixes and enchancements-    
1. NodeJS wrapper to create new course and get course details from the lab author.       
1. On-commit evaluations (using Gitlab Webhooks).      
1. After revaluation, storing the revaluation scores in the database and displaying the same on the scoreboard.    
1. Use Grunt with Jenkins to automate the build process.      
1. Write unit tests using mocha for Autolab.      
1. Prevent repeated submissions of the same code.      