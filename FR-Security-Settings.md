A summary of security settings used in the application. Most of these settings are enforced in the following files.

* deploy/keys.sh
* deploy/keys.conf
* deploy/openssl.conf

The DNS naming hierarchy for issuing security certificates is as follows.

* application url: foo.com
* main server: ms.foo.com (only after making MS sit behind Kong gateway)    
    For now, main server uses certificate issued to foo.com
* gitlab: gitlab.foo.com (only after making gitlab sit behind Kong gateway)    
    For now, main server uses certificate issued to foo.com
* load balancer: lb.foo.com
* execution node-1: en1.foo.com
* execution node-2: en2.foo.com

The keys are at present stored for backup in the following directory structure.
```shell
deploy/keys/
       gitlab/ (contains SSH keys)
              load_balancer/
              execution_nodes/
                     execution_node_1/
                     execution_node_2/
                     execution_node_3/
                     execution_node_4/
                     execution_node_5/
       main_server/ (contains SSL keys)
       load_balancer/ (contains SSL keys)
       execution_nodes/ (contains SSL keys)
                     execution_node_1/
                     execution_node_2/
                     execution_node_3/
                     execution_node_4/
                     execution_node_5/
```

The keys used by the autolab components are available in the following locations.
```shell
main_server/ssl
load_balancer/ssl
deploy/keys/gitlab/ssl
deploy/keys/gitlab/main_server
deploy/keys/gitlab/load_balancer
deploy/keys/gitlab/execution_nodes
```

### References ###
1. [keylength](https://www.keylength.com/en/compare/) - a summary of security settings from experts
1. [OWASP guidelines](https://www.owasp.org/index.php/Transport_Layer_Protection_Cheat_Sheet)    
    1. The seems to be TLS-PSK (Pre-Shared Key) or TLS-SRP. We might be able to solve the mutual authentication problem with in the framework of TLS. Again see the OWASP page for details.
    1. Select one of the tools on the OWASP page and use it to test the weaknesses in our configuration / generated certificates. Such a tool can be used in the [BATS](https://github.com/sstephenson/bats) test script for keys.sh.
1. [Certificate pinning](https://www.owasp.org/index.php/Certificate_and_Public_Key_Pinning)
