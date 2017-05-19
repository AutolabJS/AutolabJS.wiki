We want a single commandline interface with multiple options to perform routine administrative tasks of AutolabJS. The common operations performed are:

1. Install Autolab
1. Start/stop/restart the Autolab components on all machines.    
    A special case of this option is change the configuration and restart an Autolab component.
1. Update Autolab
1. Set / Change log levels
1. Get the status update on all the components    
    Status update contains live status of each of the components and their important performance metrics such as number of evaluations completed, health metrics.


We can implement a solution based on one of the following approaches.

1. Ansible commands
2. Shell script    
    The shell scripts themselves can be wrappers around Ansible commands we have now on the container maintenance page. A variation of shell script is a Make file used by [CS50](https://github.com/cs50/server/blob/master/Makefile). However, a make file-based approach is not as flexible as a shell script.

3. npm commands    
    An npm-based commands would integrate better with the rest of the application though. We can use the usual tricks of PM2, ShellJS to wrap shell scripts, ansible scripts etc. For a sample, see [whiteboard](https://github.com/prampey/Whiteboard). 

4. dedicated npm package called autolabctl which is similar to autolabcli    
    Since caporal.js implements all the best ideas of command-based interface, it is better to implement the autolabctl script using caporal.js. caporal.js is a library for building commandline apps in node.js [website](https://github.com/mattallty/Caporal.js), [tutorial](https://www.sitepoint.com/scaffolding-tool-caporal-js/)      