## How to Run Commands on Multiple Instances in AWS Systems Manager
AWS Systems Manager allows you to execute commands on multiple EC2 instances. Follow the steps below to run a command:

### 1. Open AWS Systems Manager Console
   Log in to your AWS Management Console and navigate to Systems Manager.

### 2. Access the "Run Command" Section
   In Systems Manager, go to Node Management and click on the Run Command section.

### 3. Initiate a New Command
   On the top right, click the Run Command button.

### 4. Select Command Type
   In the "Command document" section, choose `AWS-RunShellScript` as the type of command. This document allows you to run shell scripts on the instances.

### 5. Enter Commands
   In the Commands section, write the script or commands you want to execute on the selected instances.

### 6. Select Target Instances
   Under the Target selection section, choose Select instances manually. Then, from the list of available instances, pick the ones on which you want to run the command.

### 7. Execute the Command
   Scroll down to the bottom and click the Run button to execute the command on the selected instances.

---

This will initiate the command across the selected instances, and you can monitor the status of the execution in the Command history section.