The `~/AutolabJS` directory contains a git repository and `~/autolabjs-install` is a temporary directory that will be used for installation.

1. Copy a commit of the repository to `autolabjs-install`.
    ```shell
    > rm -rf autolabjs-install/*
    > cd AutolabJS
    > git checkout <branch_of_interest>
    > cp -rf ./* ~/autolabjs-install
    ```
1. Copy AutolabJS codebase to installation base directory.    
    ```shell
    > cd autolabjs-install/deploy
    > bash copy.sh 
    ```
1. Check for the existence of docker images of AutolabJS components.    
  `sudo docker images`    
    The expected output is as follows.
    ```
    execution_node      latest              ...
    load_balancer       latest              ...
    main_server         latest              ...
    ubuntu              16.04               ...
    gitlab/gitlab-ce    ce:10.1.4-ce.0      ...
    mysql               latest              ...
    ```
    If the images do not exist, please follow the steps-7 and 8 of [installation](https://github.com/AutolabJS/AutolabJS/wiki/v0.3.0-Deployment-on-Single-Machine) to import and build the necessary docker images.
1. All the further steps in the installation procedure need to be executed from the installation directory. Go to installation directory.    
    `cd /opt/autolabjs`
1. Go to `deploy/` directory.    
  `cd deploy`
1. In the `gitlab` section of inventory file, change the hostname of **gitlab** item from **localhost** to **Machine IP**.
    ```
    [gitlab]    

    <Machine_IP> ansible_connection=local ansible_python_interpreter=/usr/bin/python2 gitlab_password=<gitlab_password>
    ``` 
1. Execute the AutolabJS setup script to install node packages and create SSL certificates.    
 `bash setup.sh`
1. Run the ansible-playbook:    
   `sudo ansible-playbook -i inventory playbook-single.yml`    
   The password to be provided is that of root user  (or sudoer) of the machine.
1. Ansible installs all the components of Autolab. If the previous step executes successfully, the **installation is complete**.
1. Add cron job to restart the autolab components automatically.
    1. Login as root    
       `sudo su`
    1. Copy restart script to root account    
       `cp deploy/autolab-restart.sh /root/`
    1. Open crontab editor as root user    
       `crontab -e`
    1. Enter a job in the file to run the restart script every minute.    
       `   * * * * *	bash /root/autolab-restart.sh`
1.Run the deployment tests.    
    ```
    > cd ~/autolabjs-install/tests/deployment_tests
    > bash test.sh
    ```
