**Set up Logs Agent on Ubuntu EC2 Instance**

`sudo apt-get update -y` Update the system.

`sudo apt-get install python` Install Python.

`curl https://s3.amazonaws.com/aws-cloudwatch/downloads/latest/awslogs-agent-setup.py -O` Get the latest logs agent installation script.

`sudo python ./awslogs-agent-setup.py --region us-east-1` Run the agent setup command. Change the region to match the region of EC2 instance. We will be prompted to set paratmeters to set up the `awslogs.conf` file.

![awslogs.conf setup prompt](https://github.com/proviveknayan/my-mac-life/blob/master/images/conf-prompt.png)

`sudo nano /var/awslogs/etc/awslogs.conf` Open the agent configuration file. At the end of the file, in addition to `syslog`, we will add NGINX accees and error logs.

![awslogs.conf](https://github.com/proviveknayan/my-mac-life/blob/master/images/conf.png)

`sudo service awslogs start` or `sudo service awslogs restart` Start or restart the agent. We should now have these log groups in CloudWatch. We can create metric filter on these log groups and notifications.