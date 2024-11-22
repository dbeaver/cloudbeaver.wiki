<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Permissions](#permissions)
- [Deployment](#deployment)
<!-- END doctoc -->


## Permissions

To use this method, you need an account on Amazon Marketplace with the following permissions: 
- [FAWSMarketplaceRead-only](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAWSMarketplaceRead-only)
- aws-marketplace:Subscribe on resource

## Deployment

1. Log in to [Amazon Marketplace](https://aws.amazon.com/marketplace), find [CloudBeaver AWS](https://aws.amazon.com/marketplace/pp/prodview-kijugxnqada5i), and press **Continue to Subscribe** button.

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image.png)


2. Accept DBeaver Corporation offer by pressing **Accept Terms** and wait for request processing. 

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-1.png)


Then press **Continue to Configuration**.

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-2.png)


3. Select CloudBeaver version you need in **Software version** field, select region, 
and press **Continue to Launch**.


4. Select the desired configuration:
- In the **EC2 Instance Type** select t2.medium or more.
- In **Security group settings**, press **Create New Based On Seller Settings**.
Then press **Launch**. 

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-3.png)


5. Great! CloudBeaver instance is successfully deployed on EC2. 

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-4.png)



6. Click **EC2 Console** link, and you will see the list of your instances. The new instance will be the last one, and without a name. 
- Click on the empty field to give the instance a name. 
- Click on the Instance ID, and you will see the Instance summary. 

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-5.png)

7. Click on the open address link in the **Public IPv4 DNS** section.

![Alt text](images/cloud_deployment/CB_CE_AWS_deployment/image-6.png)

7. The page in your default web browser will be opened. You need to agree to use the self-signed certificate and change it later. [How to change certificate](#CloudBeaver-SSL-certificate-configuration)

That's all done! CloudBeaver Community instance is ready to use. On the first page, you will see the [server configuration wizard](https://github.com/dbeaver/cloudbeaver/wiki/Administration).

> **Tip:** For detailed steps on the initial setup and server management, see
> the [Managing cloud deployed services](Managing-CloudBeaver-server-on-AWS) guide.