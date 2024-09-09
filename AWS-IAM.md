<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Configuration steps](#configuration-steps)
  - [For CloudBeaver Enterprise and Team editions](#for-cloudbeaver-enterprise-and-team-editions)
    - [Step 1: Enabling AWS Authentication](#step-1--enabling-aws-authentication)
    - [Step 2: Adding an Identity Provider](#step-2--adding-an-identity-provider)
    - [Step 3: Logging in](#step-3--logging-in)
  - [For CloudBeaver AWS Edition](#for-cloudbeaver-aws-edition)
- [Special characteristics](#special-characteristics)
- [IAM permissions](#iam-permissions)
<!-- END doctoc -->

### Overview

CloudBeaver supports AWS IAM authentication to enhance security for database operations within AWS environments.

This guide details the configuration process for AWS IAM authentication, applicable to all CloudBeaver versions, with
an emphasis on the initial setup required for the AWS version.

For comprehensive setup information of AWS IAM itself, refer to
the [official AWS IAM documentation](https://docs.aws.amazon.com/iam/).

### Configuration steps

#### For CloudBeaver Enterprise and Team editions

##### Step 1: Enabling AWS Authentication

1. As an administrator, go to **Settings -> Server Configuration**.

2. Find the **AWS** option (in the Configuration section) and **AWS IAM** (in the Authentication Settings section).
   Activate this setting to enable AWS authentication.

    ![](images/authentication/aws_iam/enabling-aws-authentication.png)

3. Save the changes.

> For instructions on configuring AWS Regions, see [AWS Settings](AWS-Settings#configure-aws-regions).

##### Step 2: Adding an Identity Provider

1. As an administrator, navigate to **Settings -> Identity Providers**.

2. Click on the **+ Add** button.

3. Fill in the following fields:

    ![](images/authentication/aws_iam/aws-iam-identity-provider-setup.png)

   | Field                    | Description                                                                             |
   |--------------------------|-----------------------------------------------------------------------------------------|
   | **Provider**             | Select `AWS IAM` from the dropdown menu.                                                |
   | **ID**                   | Enter a unique identifier for the configuration.                                        |
   | **Configuration name**   | Enter a descriptive name for this configuration.                                        |
   | **Description**          | Provide a brief description of this identity provider configuration.                    |
   | **Icon URL**             | Enter the URL of an icon to represent this provider.                                    |
   | **Disabled**             | Leave unchecked to enable this identity provider.                                       |
   | **Account IDs**          | Enter AWS Account IDs, separated by commas. Only users from these accounts are allowed. |
   | **AWS session lifetime** | Specify the duration for the AWS session in seconds.                                    |

> **Tip for Account IDs:** You can create entries for different Identity Providers for a more flexible configuration.

4. Click on the **Create** button.

##### Step 3: Logging in

1. With the AWS configuration now established, proceed to the login screen.

2. You will be presented with two options for key types:
   - For permanent credentials, select `Static access keys`.
   - If using credentials that change regularly, select `Temporary access keys`.

3. Input your `Access Key` and `Secret Key` in the respective fields.
   1. If you selected `Temporary access keys`, enter your `Session Token` in the additional field that appears.
   
4. Confirm your details and click the `LOGIN` button to authenticate.

   ![](images/authentication/aws_iam/aws-iam-authentication.png)

> **Note**: To make databases available for users who log in via AWS IAM, the administrator must first add the desired
> databases. This is done by navigating to **Connections -> Cloud Connections** and including them in the Database
> Navigator.

#### For CloudBeaver AWS Edition

When configuring the CloudBeaver AWS Edition for the first time, AWS IAM credentials are mandatory. This version is
optimized for the AWS Marketplace and specifically requires IAM authentication to integrate with AWS services.

During the initial launch, you are required to input your IAM user's Access Key ID and Secret
Access Key to establish the necessary AWS integrations.

![](images/authentication/aws_iam/cloudbeaver-aws-initial-launch.png)

### Special characteristics

* **No Server-Side Key Storage**: CloudBeaver Enterprise is designed not to store AWS access and secret keys on the
  server, ensuring they are not held in databases or configuration files. This approach is crucial for maintaining the
  security of your data.

* **Automatic administrator role assignment**: The AWS user responsible for configuring CloudBeaver Enterprise automatically
  receives administrator privileges in the CloudBeaver Enterprise instance. This user will have comprehensive control over the
  instance's settings and configurations.

* **AWS account association**: Upon completing the server configuration, the AWS account of the administrator is
  associated with the CloudBeaver Enterprise instance. This means that only AWS users belonging to this specific account can
  authenticate and access this instance of CloudBeaver Enterprise.

* **User management within AWS scope**: CloudBeaver Enterprise for AWS does not support the creation of new users within its
  platform. It solely operates with existing AWS user accounts. Consequently, every user who needs access must
  authenticate through their AWS account.

* **Database Authentication Requirements**: AWS databases typically have their own authorization mechanisms, requiring
  additional authentication parameters such as a username and password. For RDS/Aurora databases using IAM
  authentication, you may only need to provide the database username, leaving the password field empty.

### IAM permissions

CloudBeaver Enterprise uses the following AWS services in order to operate with databases (most of them are optional):

- STS (required): used for user authentication
- RDS: list RDS/Aurora instances for cloud databases explorer (describeDBInstances)
- Redshift: list Redshift clusters for cloud databases explorer (describeClusters)
- DynamoDB: all DynamoDB services for DynamoDB operating. Can be read-only for read-only DynamoDB access.
- DocumentDB: list DocumentDB clusters for cloud databases explorer (describeDBClusters)
- IAM (optional): additional user/organization information read (like account organization name)

CloudBeaver Enterprise uses native database clients to connect and operate with most databases. It uses AWS services only to find  database instances and configure database connection.  
The only exception is the DynamoDB service which is a database driver by itself. You can limit DynamoDB access directly in the AWS console.