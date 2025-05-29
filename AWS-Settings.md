<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Steps to configure AWS services](#steps-to-configure-aws-services)
  - [Access AWS configuration](#access-aws-configuration)
  - [Configure an Identity Provider](#configure-an-identity-provider)
- [AWS settings for default instance credentials](#aws-settings-for-default-instance-credentials)
- [Configure AWS partitions and regions](#configure-aws-partitions-and-regions)
<!-- END doctoc -->

### Overview

This article guides you through the initial steps to configure AWS integration in CloudBeaver. 

> Once AWS integration is configured, you can access [Cloud Explorer](Cloud-Explorer), and 
> [Cloud Storage](Cloud-Storage).

### Steps to configure AWS services

<!-- PRO versions: [EE, TE] start -->
#### Access AWS configuration

1. As an administrator, go to **Settings -> Administration -> Server Configuration -> Configuration**.
2. Find the **Cloud (AWS)** checkbox and activate it.
> **Tip**: For users of the AWS Edition, activating **Cloud (AWS)** is not required as it comes pre-enabled.

![](images/aws/aws-access-server-configuration.png)
<!-- PRO versions: [EE, TE] end -->
#### Configure an Identity Provider

Configuring an Identity Provider is essential for authenticating and authorizing user access to AWS resources.
> For a list of available Identity Providers and detailed configuration instructions,
> see [Authentication Methods](Authentication-methods).

![](images/authentication/aws_openid/aws-openid-identity-provider.png)

<!-- PRO versions: [AWS] start -->
### AWS settings for default instance credentials

You can configure how AWS credentials are applied for authentication in Cloud Explorer, and Cloud Storage.

| **Setting**                          | **Description**                                                                                                         |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Use default instance credentials** | Enable to use AWS instance credentials for authentication.                                                              |
| **Shared Access Role**               | Specify an IAM role that will be assumed for user access. Requires **Use default instance credentials** to be enabled.  |

> **Tips**:
> 
> - Enable **Use default machine credentials** to simplify authentication by automatically using credentials from
> your AWS instance. 
> - Specify a **Shared Access Role** to provide limited permissions for users, separate from the instance role.
> - CloudBeaver supports various cloud-based [Secret Providers](Secret-Providers) to retrieve database credentials.


<!-- PRO versions: [AWS] end -->

### Configure AWS partitions and regions

You can configure the AWS partitions and regions where your resources are located. This ensures the system connects to
the correct environment based on your selection.

1. Go to **Settings -> Administration -> AWS Settings**.
2. In the **Partition** dropdown, select the partition where your resources are located:
    - **AWS Standard**: Standard AWS regions.
    - **AWS China**: Regions compliant with Chinese regulations.
    - **AWS GovCloud (US)**: Regions for sensitive or regulated U.S. government workloads.
3. After selecting a partition, choose one or more AWS regions from the **Region List**.
4. Click **Save** to confirm and apply your settings.

![](images/aws/configure-aws-regions.png)