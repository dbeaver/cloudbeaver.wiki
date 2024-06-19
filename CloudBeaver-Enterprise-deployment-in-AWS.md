<!-- META products: [AWS] -->
<!-- START doctoc -->
#### Table of contents
    - [Minimum requirements:](#minimum-requirements:)
  - [How to deploy AMI in AWS](#how-to-deploy-ami-in-aws)
- [Setup and control options](#setup-and-control-options)
  - [CloudBeaver server manager](#cloudbeaver-server-manager)
  - [Version update procedure](#version-update-procedure)
<!-- END doctoc -->

#### Minimum requirements:

* 2 CPUs
* 4 GB RAM
* 100 GB Storage (SSD recommended)


### How to deploy AMI in AWS

- Go to [AWS EC2](https://console.aws.amazon.com/ec2/home) -> AMI Catalog -> Community AMIs  
- Find `cloudbeaver-ee`  
- Choose version  

![Alt text](images/cloud_deployment/AWS_CB_EE_image.png)  

- **Launch Instance with AMI**  
- In the **EC2 Instance Type** select `t2.medium` or another instance that meets the [minimum requirements](#minimum-requirements).  
- In **Security group settings**, select `Allow SSH traffic`,  `Allow HTTPS traffic from the internet`,  `Allow HTTP traffic from the internet` fields.  
Then press **Launch**.   

Great! CloudBeaver instance is successfully deployed on EC2. 

## Setup and control options

### CloudBeaver server manager

`cloudbeaver` is a utility to manage a CloudBeaver server. Using this manager, you can start or stop the server, as well as update its version.

How to use manager:

1. Connect to your server through the terminal. Use SSH user as `ubuntu` if you use Ubuntu distributive, or `ec2-user` if RHEL distributive.
2. Enter `cloudbeaver` or `cloudbeaver help` to see the help menu.

### Version update procedure

The update occurs with the help of the [manager](#cloudbeaver-server-manager).

1. Connect to your server through the terminal.
2. Enter `cloudbeaver update list`
3. Choose the version you want to update.
4. Run this command: `cloudbeaver update %version%`