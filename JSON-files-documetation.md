## /main_server/conf.json
    - load_balancer -> Provides the URL of the load_balancer ('https://' + hostname + ':' +  port = URL)
    - database      -> Provides the authentication credentials for the MYSQL databse.
                       Name of the database used in MYSQL= Autolab
    - host_port     -> The port at which the Main server can be accessed. 

## /load_balancer/nodes_data_conf.json
    - Nodes       -> An array of objects in which element provides the URL ('https://' + hostname + ':' +  port = URL) of 
                     an execution nodes currently online and connected to the load balancer.
    - server_info -> Provides the URL ('https://' + hostname + ':' +  port = URL) of the main server.
    - gitlab      -> Provides the URL ('https://' + hostname + ':' +  port = URL) of the gitlab server.
    - database    -> Provides the authentication credentials for the MYSQL databse.
                       Name of the database used in MYSQL= Autolab
    - host_port   -> Provides the port though which the load balancer can be accessed.

## /execution_nodes/conf.json 
    - load_balancer -> Provides the URL ('https://' + hostname + ':' +  port = URL) of the load balancer all execution 
                       nodes are connected to.
    - gitlab        -> Provides the URL ('https://' + hostname + ':' +  port = URL) of the gitlab server.
    - host_port     -> The port the execution node is listening to.