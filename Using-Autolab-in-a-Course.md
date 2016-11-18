Please follow the steps given below in strict order.

1. If Autolab is not already installed, please do install the same. For labs with less than 200 students, We suggest that you deploy all the components of Autolab on a single machine. Please follow the instructions given on [single machine deployment](https://github.com/prasadtalasila/JavaAutolab/wiki/v0.2-beta-Deployment-on-Single-Machine) page.
1. Check the status of Autolab components. Let's say the IP address of the machine is denoted by _machine_IP_.
    
   | URL | Description |
   |-----|:----------:|
   | https://machine_IP | shows GitLab component home page |    
   | https://machine_IP:9000 | Autolab home page |    
   | https://machine_IP:9000/admin | Autolab administration page |    
   | https://machine_IP:9000/status | Status of load balancer and execution nodes |    
   All the above listed components must work before going to next step. If a component is not working, please uninstall and reinstall Autolab again.
1. Go to GitLab home page (https://machine_IP) and create an account with *lab_author* username. This account acts as the repository for posting the solutions and evaluation code for all the programming labs.
1. The self sign-up option is enabled by default on GitLab. At this time, you can advise the students to sign-up for an account on GitLab. The username must be alpha-numeric and exactly 12 characters in length.
1. Go to the admin page of Autolab (https://machine_IP:9000/admin) to configure the labs. Autolab asks for the admin passkey. Autolab authenticates the course administrator against a known pass key. After pass key authentication, Create one lab with appropriate settings. Remember to save the result by clicking on save button. Sign out of course admin section.
1. Create a solution and evaluation code for the lab. Please follow the instructions given on [creating and modifying a lab](https://github.com/prasadtalasila/JavaAutolab/wiki/v0.2-beta-Creating-and-Modifying-a-lab) to complete this step.
1. Now, you can ask the students to submit their code for evaluation. Students can follow the instructions given on [making a submission](https://github.com/prasadtalasila/JavaAutolab/wiki/v0.2-beta-Making-a-Submission) to complete the auto evaluation process