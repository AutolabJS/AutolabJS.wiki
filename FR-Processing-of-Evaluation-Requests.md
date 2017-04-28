This feature deals with processing of incoming evaluation requests. In the normal course of events, an evaluation request comes in to main server, goes through load balancer to the execution node and gets evaluated in the execution node. The evaluation results flow back from execution node to load balancer to main server to user front end.

Exception cases to the normal course of action are as follows.

1. User submits multiple evaluation requests    
    When a user submits multiple evaluation requests, these requests get can be treated in one of two ways: give the pending evaluation status message of the previous evaluation request, or take the new evaluation request and push the same to job queue. I have seen cases where both choices make sense.     
    It is better to 
1. Autolab fails to be evaluate submitted code properly 
1. Autolab takes too long to evaluate a submission request
1. Bulk evaluation / revaluation