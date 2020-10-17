### ## Welcome to the AWS-CLI-EC2 wiki!

![](https://miro.medium.com/max/700/0*Kn6kdiKffucpP71H)


**What is AWS?** 

Amazon Web Services (AWS) is an evolving cloud computing platform provided by Amazon. It provides a mix of infrastructure as a service (IaaS), Platform as a service (PaaS), and Packaged software as a service (SaaS) offerings.
AWS can be accessed in 3 ways
1. Using WEB UI(Web Interface (Console)).
2. Automation (Application Programming Interface).
3. Using CLI (Command Line Interface).

**What is AWS CLI?**

Let me start with an example….In WEB UI, we are using Chrome or any other browser as an interface to connect with AWS, Similarly... In CLI, to connect with AWS, we need an interface and this interface is AWS CLI.

Why do we use AWS CLI if we already have a WEB UI provided?
In the WEB UI, everything needs to be done manually and the CLI is mostly used to automate the things and make things happen faster or agile.

There are some benefits of using CLI over WEB UI such as -
If we want to launch many instances( let’s take a number ..say 10) in one go, we can’t do so using WEB UI. In WEB UI, we need to launch an instance manually 10 times, but in CLI, we can reduce the efforts and can launch many instances altogether.

If you are using a Linux server with no GUI, then you will have to manage AWS through the CLI. The CLI isn’t as user friendly as the web console (at least for beginners), but it does offer power users certain advantages. Writing custom scripts to automate processes is one major advantage that comes to mind. 
Generally, people who use the CLI like it for it’s more granular control over AWS services.
AWS documentation is really robust, with fully detailed docs listing all the CLI commands for various services. If you already have strong Linux skills, then using the CLI to manage AWS services should be fairly easy for you.
For the latest version of the AWS CLI: https://awscli.amazonaws.com/AWSCLIV2.msi

We need to download and install it on the top of the Operating System with which we are working. So, after installing to check whether it is successfully installed, use the command :

_`aws --version`_

![](https://miro.medium.com/max/581/1*XneWjF0JqD_qdqPQpcbhbw.png)
