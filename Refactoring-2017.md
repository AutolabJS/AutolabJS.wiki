
###Coding Standards###

* 
* 


###Overall Application###

* 
* 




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


###Execution Nodes###

* 
* 



