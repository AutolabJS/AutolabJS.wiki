##CS50##
CS50 is the introductory computer science course at Harvard University taught by Prof David J Malan. The instruction team historically evolved the instruction platform from a classic UNIX server cluster in University (2009). Over the next two years (2009-2011), the instruction team migrated to Amazon EC2 cluster which helped host the course for 700 students at a cost of $4665 per semester in 2011. In 2012, the instruction team released a virtual machine based on Fedora distribution. The installation scripts and `yum` packages were created for installing the needed course software. The virtual appliance gives complete administrative privileges to the students. Students can use the same VM for other CS courses and customize the VM as per their wishes.

Right now, the architecture of CS50 course software is best illustrated using the following diagram.

[[images/cs50-architecture.png]]

On the server side, the crucial components are *CS50 Sandbox* which also contains *CS50 Check* component. Both *CS50 Sandbox* and *CS50 Check* provide REST API for interaction. CS50 Sandbox is responsible for executing user code in a temporary sandbox. User code is sent to the sandbox via a JSON HTTP request and a request for evaluation is submitted. The Sandbox setups temporary root permissions, sets limits on resource usage with the help of security enhanced Linux module (see strace, seunshare, pam_limits). CS50 check runs a series of tests on the sandboxed code. The tests themselves are specified in json file as a set of chained tests with strict ordering. If test1 precedes test2 in order, then test1 must pass before test2 can be applied. This chaining has been implemented using javascript call backs.


####CS50 References####

| | | | | |
|-----------------------------------------| ---------------------------------| ---------------------------------| ---------------------------------| ---------------------------------|
| [CS50 Sandbox code](http://cs.harvard.edu/malan/projects/) | [CS50 Appliance Download](http://mirror.cs50.net/appliance50/) | [CS50 Appliance Manual](https://manual.cs50.net/) | [Debian binaries](http://mirror.cs50.net/ide50/2015/dists/trusty/main/binary-amd64/) | [CS50 course](https://cs50.net/) |    
| [CS50 Sandbox readme](http://cs.harvard.edu/malan/sandbox50/readme.html) | [CS50 GitHub](https://github.com/cs50) | [with c9 webIDE](https://run.cs50.net/) |

    

