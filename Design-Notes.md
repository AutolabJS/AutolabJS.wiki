##Execution Nodes##
###Secure Execution###
We must strive to undertake secure execution of user code with bare minimal privileges. We initially thought of containers as a cost effective way of achieving the effect. The idea is to create a container in advance, keep the container running in anticipation of user request. Once an evaluation request comes, the user files are copied into the container via mapped volumes, evaluated inside the container, and the results are left in the mapped volume itself. At the end of the evaluation work, the container is stopped and deleted. Done this way, one users code evaluation has no way of influencing subsequent code evaluations. We can take advantage of Docker API and wrapper clients to perform the fast life cycle management of containers.

