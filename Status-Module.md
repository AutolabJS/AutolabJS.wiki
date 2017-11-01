This page describes the status module that would be incorporated at load_balancer/status.js

The module status.js has one class **Status**

The class **Status** has two methods apart from it's constructor.
The description for methods is as given below:

1. constructor:

    Purpose: Instantiate an object of the class Status

    Parameters: _nodes_ : This variable stores an array of nodes that are specified in the configuration file at `deploy/configs/load_balancer/nodes_data_conf.json`. 

    Invoked by: load_balancer.js

2. selectActiveNodes:

    Purpose: From the given array of nodes, it checks whether each node is working or not, using the function checkComponentStatus(node) and returns an array of active nodes.

    Parameters: _nodes_ : This variable is provided by the constructor. It has an array of nodes, each of whose working needs to be checked.

    Output: Array of working nodes. Each node in the array is of the format:
```json
    {
       hostname: value,
       port: value
    }
```
    Invoked by: load_balancer.js to initialize it's node_queue which is used to store the active nodes that can be used for an evaluation request.

3. checkStatus:

    Purpose: From the given array of nodes, it checks whether each node is working or not, using the function checkComponentStatus(node), and returns a JSON object which contains the status of all nodes specified by the parameter _nodes_.

    Parameters:  _nodes_ : This variable is provided by the constructor. It has an array of nodes, each of whose working status needs to be returned.

    Output: A JSON object which has the status of all the nodes, in an array _components_ specified by _nodes_. A sample JSON object returned would be as:
```json
    {
       components: [
                      { 
                         "role": "execution_node",
                         "hostname": "value",
                         "port": "value",
                         "status": "up"|"down"
                      }
       ]
    }
```
    Invoked by: load_balancer.js, when a request is made for /status page on the server.

Apart from the class _Status_ and it's methods, there is an additional method which is not exported and is private to the status.js module. The method is:

checkComponentStatus:

    Purpose: This method sends a request to the node specified by the parameter _node_ and checks if it is working.

    Parameters: _node_ : The node whose working needs to be verified. The format of _node_ is as follows:
```json
    {
       hostname: value,
       port: value
    }
```
    Output: After verifying the working of the node, the method returns a JSON object which is of the following format:
```json
    { 
       "role": "execution_node",
       "hostname": "value",
       "port": "value",
       "status": "up"|"down"
    }
```
    Invoked by: Methods _checkStatus_ and _selectActiveNodes_ invoke this method during their execution.
