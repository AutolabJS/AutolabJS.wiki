
### SSH vs HTTPS ###
The SSH communication between execution_node(s) and gitlab components is needed for code copying. In future, we also want to commit code testing results to student submissions as well. That's why its important for execution node(s) to have root-level access to gitlab using SSH key. Your suggestion on HTTPS works only using username and passwords. We can't feed these details manually in an automated deployment scenario.

Right now, we use different SSH keys for each execution node. In case of compromise of one execution node, we only have to replace that key. Ideally we would limit the gitlab repository access of execution nodes to read / commit levels to selected repositories only. That is possible to implement using gitlab API, but we are yet to implement such restrictions.

Except for execution nodes - gitlab communication, all other interactions in AutolabJS happen using HTTPS.


### REST API ###


### Socket.io Events ###
Some of the socket events used between main server and client browser are documented on [refactoring suggestions](https://github.com/AutolabJS/AutolabJS/wiki/Refactoring-Suggestions) page.

#### References ####
1. Comparison of AJAX and Socket.io: [1](https://dzone.com/articles/nodejs-speed-dilemma-ajax-or), [2](https://www.quora.com/Is-Socket-IO-more-scalable-than-AJAX), [3](http://stackoverflow.com/questions/7193033/nodejs-ajax-vs-socket-io-pros-and-cons)
1. [socket.io sample usage](https://github.com/AutolabJS/AutolabJS/wiki/KGR-Literature-Review#socketio-protocol-operations-and-sample-usage)
1. [socket.io events](https://github.com/AutolabJS/AutolabJS/wiki/Refactoring-2017) used in AutolabJS (see the end of the document)