**Create AWS IAM role for EC2 Instance**

Create an IAM `policy` for 'CloudWatch Logs' `service` and add listed permissions for all resources. We will name the policy as CWLogsPolicy.

![CloudWatch Logs Policy](https://github.com/proviveknayan/my-mac-life/blob/master/images/CWLogsPolicy.png)

Create IAM `role` for EC2 and attach CWLogsPolicy policy to it. We will name the role as CWLogsRole.

Select the EC instance. `Actions > Instance Settings > Attach/Replace IAM Role`. Attach the CWLogsRole `role` to the EC2 instance. 

CloudWatch now has all the permissions to access EC2 logs. Creating the IAM Role is a one time process and can be attached to any instance to send the logs to CloudWatch.

**Set up Logs Agent on Ubuntu EC2 Instance**

`sudo apt-get update -y` Update the system.

`sudo apt-get install python` Install Python.

`curl https://s3.amazonaws.com/aws-cloudwatch/downloads/latest/awslogs-agent-setup.py -O` Get the latest logs agent installation script.

`sudo python ./awslogs-agent-setup.py --region us-east-1` Run the agent setup command. Change the region to match the region of EC2 instance. We will be prompted to set paratmeters to set up the `awslogs.conf` file.

![awslogs.conf setup prompt](https://github.com/proviveknayan/my-mac-life/blob/master/images/conf-prompt.png)

`sudo nano /var/awslogs/etc/awslogs.conf` Open the agent configuration file. At the end of the file, in addition to `syslog`, we will add NGINX accees and error logs.

![awslogs.conf](https://github.com/proviveknayan/my-mac-life/blob/master/images/conf.png)

`sudo service awslogs start` or `sudo service awslogs restart` Start or restart the agent. We should now have these log groups in CloudWatch.

Going further, we can create metric filter on these log groups and alarms based on these filters.