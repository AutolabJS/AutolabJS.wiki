
###Coding Standards###

* Use Js closures for function level scoping.
* module private functions and objects.
* Use PhantomJs for end to end testing
* Unit testing using macha-chai.

* Jslint in travis pipeline.
* Use code Auto-formatter for Js.
* Use nginx for serving static html content.
* Use Main Server as pure-API.
* All commits happen through PRs.



###Overall Application###

* Rename "Test" folder to example.
* Add node_modules to .gitignore
* Reformat travis.yml as per clinical bioportal repository.





###Main Server###

* 
* 




###Load Balancer###

* Removal of repeated and unused lines, along with the TESTING flags throughout the load balancer.
* Modifying the use of core modules sys and exec. 
* Refactoring double declaration of checkConnection request to a single function.
* Use of ca certificates for two way verification of the https request between the client and the request responder.
* Returning of status response in json format instead of string.
* Job-id inclusion for nodes and job queues.
* All API calls must be converted from simplex to duplex.
* Allowing only configured nodes to be added via the addNode request.
* Keeping SQL connection alive 
* Refactoring start up scripts to support ansible way. 
* All the functionality of the load balancer can be split up into three parts.    
    1. Maintenance of the execution node status.
    1. interactions with the MySQL
    1. Communication with the main server and execution nodes    
    These can probably placed in three different modules.

###Execution Nodes###

* Removal of repeated and unused lines, along with the TESTING flags throughout the execution node.
* Integrate PM2 module in place of "exec".
* Proper use of path.join.
* Replace hard-coded filenames with yaml config files.
* Use proper JSON object and function to collect request info to avoid long code and make exec-command.(41-43)
* Dump error,stderr,stdout to log file.
* Figure out use of array.pop and comment.pop extra spaces.
* Rename array variable as marks.
* Minimize temporary variables.
* Validate config files.
* Move all variable declarations to the top of the file.
* Use of lines 132-136.
* Move server listen to top.
* Handle all scenarios of response to the request.



