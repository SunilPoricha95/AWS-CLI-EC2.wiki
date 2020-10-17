### ## Welcome to the AWS-CLI-EC2 wiki!

![](https://miro.medium.com/max/700/0*Kn6kdiKffucpP71H)


**What is AWS?** 

Amazon Web Services (AWS) is an evolving cloud computing platform provided by Amazon. It provides a mix of infrastructure as a service (IaaS), Platform as a service (PaaS), and Packaged software as a service (SaaS) offerings.
AWS services can be accessed in 3 ways
1. Using WEB UI(Web Interface (Console)).
2. Automation (Application Programming Interface).
3. Using CLI (Command Line Interface).

**What is AWS CLI?**

We are using Chrome or any other browser as an interface to connect to your AWS accounts. Similarly, In CLI, to connect with AWS account/services, we need an interface and this interface is known as AWS CLI.

Why do we use AWS CLI if we already have a WEB UI provided?
In the WEB UI, everything needs to be done manually and the CLI is mostly used to automate the things and make things happen faster or agile.

There are some benefits of using CLI over WEB UI such as -
If we want to launch many instances( let’s take a number ..say 10) in one go, we can’t do so using WEB UI. In WEB UI, we need to launch an instance manually 10 times, but in CLI, we can reduce the efforts and can launch many instances altogether.

If you are using a Linux server with no GUI, then you will have to manage AWS through the CLI. The CLI isn’t as user friendly as the web console (at least for beginners), but it does offer power users certain advantages. Writing custom scripts to automate processes is one major advantage that comes to mind. 
Generally, people who use the CLI like it for it’s more granular control over AWS services.
AWS documentation is really robust, with fully detailed docs listing all the CLI commands for various services. If you already have strong Linux skills, then using the CLI to manage AWS services should be fairly easy for you.
For the latest version of the AWS CLI: https://awscli.amazonaws.com/AWSCLIV2.msi

We need to download and install it on the top of the Operating System with which we are working. So, after installing to check whether it is successfully installed, use the command :

_aws --version_

![](https://miro.medium.com/max/581/1*XneWjF0JqD_qdqPQpcbhbw.png)

Now, as we can see AWS CLI is installed.

![](https://miro.medium.com/max/700/1*ecAjjRgt_sYu_A4b5lNOHA.png)

In order to access the AWS services from the CLI, we need to set-up an IAM user with appropriate permissions.

**Step 1.** From the AWS dashboard, search for the “IAM” service as shown below, and select it.

![](https://miro.medium.com/max/585/0*MXRmOPEBaNajBu4T.png)

**Step 2.** Now, you will be seeing something like shown below, from there select the “Add user” icon under the “Users”.

![](https://miro.medium.com/max/643/0*7xof_kyp5oN8xPWq.png)

**Step 3.** On this screen, provide the details for the IAM user:

*  User name = ***
*  Access type = Programmatic access

We have only checked the “Programmatic access” because we only want this user to have access to “Command Line Interface”.

![](https://miro.medium.com/max/700/0*C9RDZXLxoyO45cs6.png)

If you want to access it from the AWS management console also,you can select the second option too.

**Step 4.** Set Permissions →

Go with → Attach Existing Policies Directly.
Now select → POWER USER ACCESS

**Create User**
Remember I did not create any security group or any key pair while creating this IAM user.

**Step 5.** Download “credentials.csv”

On this screen, you will be only prompted to download the “credentials.csv” file only once, so make sure you download them to your computer at this point.

![](https://miro.medium.com/max/700/0*i7Y-3A_0lL6_Dep6.png)

So now we are done with the set-up of IAM user.

We now need to configure the IAM User that we just created. For the first time, we need to run this command.

`aws configure`

![](https://miro.medium.com/max/700/0*4JCwS0KryEHScfXW)

Now, we are done with the configuration/login part.

I verified it by viewing all the previously present instance using the command
The name of the command.

_`NAME`_
       _`describe-instances `_

![](https://miro.medium.com/max/700/1*Lv2ZTv_8QRLNCwCy9pns8Q.png)

## **How can we create a new Key-Pair in our AWS account?**

You can get help with any command when using the AWS Command Line Interface (AWS CLI). To do so, simply type help at the end of a command name.

For example, the following command displays help for the general AWS CLI options and the available top-level commands.

`$ aws help`

The following command displays the available Amazon Elastic Compute Cloud (Amazon EC2) specific commands.

`$ aws ec2 help`

![](https://miro.medium.com/max/700/1*ej5h-mbGVqRckb4w7vAM6w.jpeg)

The following example displays detailed help for the Amazon EC2
Now we can go with creating a key pair using the command provided in ec2 help. To create a key pair, use the create-key-pair command with the `--query` option, and the `--output text` option to pipe your private key directly into a file.

`aws ec2 create-key-pair --key-name taskkey`

![](https://miro.medium.com/max/700/1*3cdR03OQvQjWYFExDScDbQ.jpeg)

Now if we want to verify that my keypair is created successfully, we can do so by checking it in AWS management console too.

## **How can we create a security group in our AWS account through CLI?**



