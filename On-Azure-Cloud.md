Installation instructions on Azure cloud


#Installation
Installation Instructions for individual components:
https://github.com/prasadtalasila/JavaAutolab/wiki/Deploying-using-Docker

* Install Docker on both VMs
* Set up MySQL on VM1 
* Set up GitLab on VM1
* Set up Main Server on VM1
* Set up Load Balancer on VM1
* Set up a reasonable number of execution containers on VM2.

#Security Rules for Main Server VM:
###Inbound Allowed


**default-allow-ssh**

Source: Any

Protocol: TCP

Port: *

Destination: Any

Port: 22



**student_main_server**

Source: Any

Protocol: Any

Port: *

Destination: Any

Port: 9000 (or the main server host port)



**gitlab_http**

Source: Any

Protocol: Any

Port: *

Destination: Any

Port: 80



**gitlab_https**

Source: Any

Protocol: Any

Port: *

Destination: Any

Port: 443


###Outbound
None
 

#Security Rules for Execution Node VM:
###Inbound Allowed
**default-allow-ssh**

Source: Any

Protocol: TCP

Port: *

Destination: Any

Port: 22


###Outbound
None