# AWS Boto3 python scripts to create and manage EC2 instance and custom VPC

This repository contains two Python scripts to automate the creation and deletion of AWS EC2 instances and associated VPC resources using Boto3, the AWS SDK for Python.

# Preriquisites:

- Python 3.6 or higher (or python3.12-venv)
- Boto3 library
- AWS credentials configured or use enviroment variables
- Apply via an EC2 server

# create_ec2.py

This script creates a Virtual Private Cloud (VPC) and associated resources, including an Internet Gateway, a public subnet, a route table, a security group, and an EC2 instance.

# Steps and descriptions:

- Ensure AWS CLI is installed and configured

- Create a virtual environment and install boto3

- Initialize a session using Amazon EC2: Initializes Boto3 resource and client for interacting with EC2 service.

- Create a VPC: Creates a VPC with a specified CIDR block.

- Enable DNS support for the VPC: Enables DNS resolution and DNS hostnames for the VPC.

- Create and attach an Internet Gateway: Creates an Internet Gateway and attaches it to the VPC.

- Create a public subnet: Creates a public subnet within the VPC in the specified Availability Zone.

- Create a route table and a public route: Creates a route table and adds a route to the internet via the Internet Gateway.

- Associate the route table with the subnet: Associates the route table with the public subnet, making the subnet public.

- Create a security group: Creates a security group within the VPC and authorizes ingress (inbound traffic) on ports 22 (SSH), 80 (HTTP), 443 (HTTPS), and a range from 3000 to 11000 (custom applications).

- Function to create EC2 instances: Defines a function to create EC2 instances with specified configuration: AMI ID, instance type, key pair, network interface, tags, and placement in the specified Availability Zone.

- Create the instances: Calls the function to create the specified number of instances and prints details of the created instances.


# Usage:
- python create_ec2.py


# How to execute the scripts:

1. Ensure AWS CLI is configured:

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

sudo apt install unzip

unzip awscliv2.zip

sudo ./aws/install

aws configure   

2. Create a virtual environment and install boto3, run the following commands one after the other to actualize the venv.

python3 -m venv myenv

source myenv/bin/activate

pip install boto3


![alt text](image.png)

3. Save the create_ec2.py script in your env

4. run the script like: python create_ec2.py


![alt text](image-1.png)


# destroy_resources.py

- This is the cript to destroy the resources created above, the error indicates that the route table still has dependencies, which usually means it is still associated with one or more subnets or has active routes that need to be deleted first. To resolve this, you need to:

1. Disassociate the route table from the subnet.
2. Delete any custom routes in the route table before deleting the route table itself. 

- Script explanations:

1. Initialize a Session Using Amazon EC2: This initializes the Boto3 resource and client for interacting with the EC2 service.

2. Define Resource IDs: These variables store the IDs of the resources created by your script, input the appropriate variables.

3. Terminate All Instances Within the VPC: This part filters all instances within the specified VPC and terminates them. It waits until each instance is fully terminated before proceeding.

4. Detach and Delete the Internet Gateway: This detaches the internet gateway from the VPC and then deletes it.

5. Disassociate the Route Table from the Subnet: This disassociates the route table from any subnets. The route table can have multiple associations, and this ensures all are removed.

6. Delete Custom Routes in the Route Table: This deletes any custom routes in the route table, except for the default local route.

7. Delete the Route Table: After disassociating and deleting custom routes, the route table can be deleted.

8. Delete the Security Group: This deletes the security group associated with the VPC.

9. Delete the Subnet: This deletes the subnet.

10. Finally, Delete the VPC: After all other resources are deleted, the VPC itself can be deleted.


# Conclusions:

The script automates the entire process of setting up a VPC with all necessary components and launching an EC2 instance within it using AWS SDK for python. It also ensures proper tagging and placement of resources for better management and organization.
Feel free to tweak it.
