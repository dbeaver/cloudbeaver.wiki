<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Steps to configure AWS services](#steps-to-configure-aws-services)
  - [Access server configuration](#access-server-configuration)
  - [Configure an Identity Provider](#configure-an-identity-provider)
  - [Configure AWS regions](#configure-aws-regions)
<!-- END doctoc -->

### Overview

This article guides you through the initial steps to configure AWS integration in CloudBeaver. 
Once AWS integration is configured, you can access [Cloud Explorer](Cloud-Explorer), and 
[Cloud Storage](Cloud-Storage).

### Steps to configure AWS services

<!-- PRO versions: [EE, TE] start -->

#### Access server configuration

1. As an administrator, go to **Settings -> Server Configuration (tab) -> Configuration**.
2. Find the **AWS** checkbox and activate it.

> **Tip:** For users of the AWS Edition, activating **AWS** is not required as it comes pre-enabled.

![](images/aws/aws-access-server-configuration.png)

<!-- PRO versions: [EE, TE] end -->

#### Configure an Identity Provider

Configuring an Identity Provider is essential for authenticating and authorizing user access to AWS resources.

> For a list of available Identity Providers and detailed configuration instructions,
> see [Authentication Methods](Authentication-methods).

![](images/aws/configure-an-identity-provider.png)

#### Configure AWS regions

1. Go to **Settings -> AWS Settings (tab)**.
2. Choose the AWS Region or Regions where your resources are located.
3. Click **Save** to confirm and apply your region settings.

![](images/aws/configure-aws-regions.png)

> **Tip:** The GovCloud checkbox allows you to access AWS regions that are specifically isolated to host sensitive data
> and regulated workloads in compliance with U.S. government security and compliance requirements. 