## Permissions

To use this method, you need an account on Amazon Marketplace with the following permissions: 
- [FAWSMarketplaceRead-only](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-central-1#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAWSMarketplaceRead-only)

## Deployment

1. Log in to [Amazon Marketplace](https://aws.amazon.com/marketplace), find [CloudBeaver AWS](https://aws.amazon.com/marketplace/pp/prodview-kijugxnqada5i), and press **Continue to Subscribe** button.

<img width="1127" alt="Screenshot 2023-10-27 at 18 08 43" src="https://github.com/dbeaver/pro/assets/12581569/a376a7e5-49f5-494a-9cba-7ecb7803e384">

Then press **Continue to Configuration**.

<img width="1155" alt="Screenshot 2023-10-27 at 18 09 41" src="https://github.com/dbeaver/pro/assets/12581569/55b61382-fa92-47de-a5d7-bad2f1b5ac5d">

2. Select CloudBeaver version you need in **Software version** field, select region, 
and press **Continue to Launch**.


3. Select the desired configuration:
- In the **EC2 Instance Type** select t2.medium or more.
- In **Security group settings**, press **Create New Based On Seller Settings**.
Then press **Launch**. 

<img width="843" alt="Screenshot 2023-10-27 at 18 29 45" src="https://github.com/dbeaver/pro/assets/12581569/62b784d6-02bc-4d08-a94b-fd79c43bceff">


4. Great! CloudBeaver instance is successfully deployed on EC2. 

![Screenshot 2023-10-27 at 13 05 02](https://github.com/dbeaver/pro/assets/12581569/0917125b-7d78-43d8-ba07-7488b2d4d10a)

5. Click **EC2 Console** link, and you will see the list of your instances. The new instance will be the last one and without a name. 
- Click on the empty field to give the instance a name. 
- Click on the Instance ID, and you will see the Instance summary. 

<img width="1163" alt="Screenshot 2023-10-27 at 18 44 46" src="https://github.com/dbeaver/pro/assets/12581569/a894daae-b754-43ac-ac94-2994ce7d89b2">

6. Click on the open address link in the **Public IPv4 DNS** section.

<img width="1141" alt="Screenshot 2023-10-27 at 18 51 49" src="https://github.com/dbeaver/pro/assets/12581569/de7dbac3-08fb-4911-a2a0-adb73c773fa0">

7. The page in your default web browser will be opened. You need to agree to use the self-signed certificate and change it later. [How to change certificate](#how-to-change-certificate)

That's all done! CloudBeaver AWS instance is ready to use. On the first page, you will see the [server configuration wizard](https://github.com/dbeaver/cloudbeaver/wiki/Administration).

