This page describes the **Status** module that would be incorporated at `load_balancer/status.js`

The module `status.js` has one class **Status**

The class **Status** has two methods apart from it's constructor.
The description for it's methods are as given below:

1. `constructor(nodes)`:

    1. Purpose: Instantiate an object of the class Status and set the class variable `nodes`'s value to the parameter `nodes` 

    2. Parameters: 
    
        1. `nodes` : This variable stores an array of nodes which are specified in the configuration file at `deploy/configs/load_balancer/nodes_data_conf.json`. 

    3. Invoked by: `load_balancer.js`

2. `selectActiveNodes()`:

    1. Purpose: From the array of nodes `nodes`, it checks whether each node is working or not, using the method `checkComponentStatus(node)`, and returns an array of active nodes.

    2. Class variables used:

        1. `nodes` : This variable is a private variable of the class initialized by the constructor. It has an array of nodes, each of whose working needs to be checked.

    3. Output: Array of working nodes. Each node in the array is of the format:    

    ```javascript
    {
       "hostname": "value",
       "port": "value"
    }
    ```             
  
    4. Invoked by: `load_balancer.js` to initialize load balancer's node_queue, which is used to store the active nodes that can be used for an evaluation request.

3. `checkStatus()`:

    1. Purpose: From the array of nodes `nodes`, it checks whether each node is working or not, using the function `checkComponentStatus(node)`, and returns a JSON object which contains the status of all nodes specified by the parameter `nodes`.

    2. Class variables used:  
        1. `nodes` : This variable is a private variable of the class initialized by the constructor. It has an array of nodes, each of whose working status needs to be returned.

    3. Output: A JSON object which has the status of all the nodes, in an array `components` specified by `nodes`. A sample JSON object returned would be as:    

    ```javascript
    {
       "components": [
          { 
            "role": "execution_node",
            "hostname": "value",
            "port": "value",
            "status": "up|down"
          }
       ]
    }
    ```     

    4. Invoked by: `load_balancer.js`, when a request is made for `/status` page on the server.

Apart from the class **Status** and it's methods, there is an additional method which is not exported and is private to the status.js module. The method is

1. `checkComponentStatus(node)`

    1. Purpose: This method sends a request to the node specified by the parameter `node` and checks if it is working.

    2. Parameters: 
        1. `node` : The node whose working needs to be verified. The format of `node` is as follows:

        ```javascript
        {
          "hostname": "value",
          "port": "value"
        }
        ```    

    3. Output: After verifying the working of the node, the method returns a JSON object which is of the following format:    

    ```javascript
    { 
      "role": "execution_node",
      "hostname": "value",
      "port": "value",
      "status": "up|down"
    }
    ```

    4. Invoked by: methods `checkStatus()` and `selectActiveNodes()` during their execution.

The logging would be handled by [winston](https://www.npmjs.com/package/winston) logger which provides greater flexibility while logging the operation status or error messages.