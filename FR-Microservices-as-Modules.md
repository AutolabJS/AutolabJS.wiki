At the moment, we are treating each microservice (Main Server, Load Balancer and Execution Node) as a standalone application. It might be advantageous to split the existing code base of each of these microservices into two parts.

#### Configurable library module
The configurable library module can receive the configuration parameters for the environment and complementary services. It does not depend on any hard coded environment parameters.

The library must be cleaning up after itself. At the moment, there is no such clean up (mostly release of resources such as sockets) after the service exits.

When library is being designed, we should give enough thought to make these modules work really well in serverless computing mode.

#### Launch script
The launch script is responsible for reading configuration parameters from file system, creating proper configuration objects, importing the microservice library and then launching the service. This launch script obviously is going to be a java script file. 

---

Certainly libraries such as **mocha** seemlessly work in both the library and the cli modes. We can learn much from their coding structure.

The lessons learnt and applied in the context of autolabcli to create a 100% testable modules must be religiously applied for newly created modules as well.