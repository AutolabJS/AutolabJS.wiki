The load balancer can be broken down into 2 conponents(LB1 and LB2) . One would handle communications with the main server, mysql and execution nodes.
The second would schedule the process and dynamically change the number of execution nodes.

Assumptions when devising a mechanism for addition/removal of nodes - 
1. The amount of time taken for execution of one submission is 5 seconds.
2. Out of all the pending jobs, each node gets a maximum of 5 submissions to execute.
3. Hence the maximum waiting time for each submission is 25 seconds.
1. The second component of the load balancer will have an array of unused ports from 8081 to 8181 from which the new nodes will be attached, one node_queue, array with all the available nodes and job_queue, array with all the pending jobs.
2. When LB1 recieves from the main server, forwards the request to LB2 -  
   if node is available : 
       send the job with the scheduled node to LB1
   else if number_of_jobs >= number_of_nodes*5 :
       create a new node, send the job with the new node to LB1
   else : 
       wait for a node to complete execution.    
3. When LB1 receives a submission from one of the nodes, it forwards the score to the main server, and ammends the database. The node details are sent to LB2 -
   if number_of_nodes*5 >= number_of_jobs :
       remove node
   else :
       if job is pending :
           send the job with the node_details to LB1 for execution
       else :
            add node to queue

4. Use Docker swarm for dynamic creation and destruction of execution nodes.

### References
1. See the plugin architecture of **botpress**    
    [botpress](https://botpress.io/) - wordpress-like bot creation framework [github]
1. node plugin systems - [Architect](https://github.com/c9/architect), comparison - [1](https://mario.fyi/dependency-injection-in-node-js-and-other-architectural-patterns/), [2](https://medium.com/@ohbytheway/architecture-using-architect-8c8bb7d0277a)    