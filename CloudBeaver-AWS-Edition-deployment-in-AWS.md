<!-- frontmatter client=Web -->
<!-- META products: [AWS] -->
> **Note**: This deployment method is available in the [AWS](AWS-Overview) edition only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Access the AMI catalog](#access-the-ami-catalog)
- [Launch your instance](#launch-your-instance)
- [Security group setup](#security-group-setup)
- [Review and launch](#review-and-launch)
- [Initial setup](#initial-setup)
- [Domain setup](#domain-setup)
<!-- END doctoc -->

### Overview

CloudBeaver AWS can be deployed on AWS using a preconfigured Amazon Machine Image (AMI).

### Prerequisites

Before you start, ensure you have an **AWS account**. If you don’t have one, you can create it on
the [AWS signup page](https://aws.amazon.com/resources/create-account/?p=ft&z=subnav&loc=4).

### Access the AMI catalog

1. Log in to your AWS account and go to the **EC2 Dashboard**.
2. From the left-hand menu, select **AMI Catalog** under **Images**.
3. In the AMI catalog, click on **Community AMIs**.
4. In the **Search bar**, type `cloudbeaver-aws` and hit <kbd>Enter</kbd>.
5. You’ll see a list of available AMIs. Select the version of CloudBeaver you’d like to deploy. 
   
   > **Tip**: Choose the most up-to-date version to get the latest features.

### Launch your instance

1. After selecting the AMI, click **Launch Instance with AMI**.
2. Choose an **Instance Type** that meets the minimum requirements:
    - 2 CPUs
    - 4 GB RAM
    - 100 GB SSD storage (recommended)

### Security group setup

1. During instance configuration, set up your **security group**:
    - For security reasons, it’s recommended **not to make the instance publicly accessible**.
    - Limit inbound traffic to specific traffic from IPs (e.g., your office IP address) or subnets and only open the
      necessary ports:

        - **Allow SSH traffic** (Optional): For administration and secure remote access.
        - **Allow HTTPS traffic from the internet**: To securely serve content over the web.
        - **Allow HTTP traffic from the internet**: For basic web traffic access.

> **Tip**: Learn more about AWS security group best practices in
> the [AWS Security Groups documentation](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html).

### Review and launch

1. After configuring all the settings, review your instance details.
2. (Optional) Select or create a
   new [key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) to access the instance later
   via [SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html).
3. Click **Launch instance**.
4. Once the instance launches, monitor its status in the EC2 dashboard.
5. Begin the initial setup of the CloudBeaver.

### Initial setup

1. In your browser, go to `http://<Instance_IP>/`, where `<Instance_IP>` is the public IP address of your instance.

2. You’ll be redirected to CloudBeaver’s initial configuration wizard to complete the setup.

### Domain setup

After the initial setup, you can configure the domain.

1. To automatically generate a domain, navigate to **Settings -> Administration -> [AWS Settings](AWS-Settings)** and enter
   your [Agreement ID](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/marketplace-manage-subscriptions.html).

    > If you're setting up the domain manually, the Agreement ID is not required.

2. Navigate to the **Domain Manager** tab and follow the [instructions](Domain-Manager) to set up your domain.