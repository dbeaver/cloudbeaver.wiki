<!-- frontmatter client=Web -->
<!-- META products: [AWS] -->
<!-- START doctoc -->
#### Table of contents
- [CloudBeaver AWS key features](#cloudbeaver-aws-key-features)
- [Integrated database drivers](#integrated-database-drivers)
- [Supported databases](#supported-databases)
- [Subscription and licensing](#subscription-and-licensing)
  - [Initial setup](#initial-setup)
  - [CloudBeaver AWS updates](#cloudbeaver-aws-updates)
- [Support](#support)
  - [Troubleshooting](#troubleshooting)
<!-- END doctoc -->


[CloudBeaver AWS](https://aws.amazon.com/marketplace/pp/prodview-kijugxnqada5i) is a multi-user web tool for managing
databases, built to work with Amazon Web Services (AWS). It allows teams to collaborate easily and take advantage of AWS
infrastructure. This edition is especially useful for teams and organizations using AWS cloud environments. It provides
a shared, web-based platform for managing databases, making it easier to collaborate, access, and manage data while
using AWS infrastructure.

## CloudBeaver AWS key features

The CloudBeaver AWS Edition provides a powerful set of features tailored for database management within the AWS
ecosystem. These features focus on seamless integration with AWS services, scalability, security, and collaboration.

- **AWS Services**
    - **Cloud Explorer**: A tool for managing and connecting cloud-hosted databases. [Learn more](Cloud-Explorer).
    - **Amazon S3 support**: Manage cloud storage directly from CloudBeaver by integrating with Amazon
      S3. [Learn more](Cloud-Storage).

- **Secure access**
    - **Access management**: CloudBeaver AWS integrates IAM, SAML, OpenID, and various security identity providers to
      provide secure access. [Learn more](Authentication-methods).
    - **User management**: Centralize access control with admin tools. Import users directly from identity providers
      like
      Google, Okta, and Azure. [Learn more](Administration-Users-Provisioning).

- **Collaboration**
    - **Multi-user collaboration**: Collaborate in real-time with multiple users, setting custom teams and permissions
      to
      maintain data security.
    - **Query history**: Track and review past queries. [Learn more](Query-History).

- **Data management and SQL development**
    - **Data filters and views**: Utilize flexible filters and interactive views for efficient data
      handling. [Learn more](Data-editor).
    - **SQL development tools**: Enhance SQL development with autocomplete, syntax highlighting, and script execution
      capabilities. [Learn more](SQL-Editor).

- **Data import/export**
    - **Data export**: Export data to a variety of formats, including CSV, Excel, and
      more. [Learn more](Data-export).
    - **Data import**: Import data from files directly into your database. [Learn more](Data-import).

- **Data Visualization**
    - **Entity relationship diagrams**: Visualize database schemas through entity-relationship
      diagrams. [Learn more](Entity-Diagrams).

- **Query development**
    - **AI assistant in SQL Editor**: Integrates an AI assistant to offer guidance and automation within the
      SQL Editor. [Learn more](AI-Smart-Assistance).
    - **Search in query history**: Enables searching through previous queries for easier management and
      reuse. [Learn more](Query-History)
    - **Visual query builder**: Provides a graphical interface to construct SQL queries without writing
      code. [Learn more](Visual-Query-Builder).

## Integrated database drivers

CloudBeaver AWS has a comprehensive set of JDBC drivers, offering connectivity to various databases without needing
separate downloads and configurations.

## Supported databases

The CloudBeaver AWS provides support for a wide range of databases. For a full list of supported databases, refer
to [Supported databases](Supported-databases).

## Subscription and licensing

CloudBeaver AWS is available for subscription through
the [AWS Marketplace](https://aws.amazon.com/marketplace/pp/B08QTY2JTF). The subscription price depends on the instance
size you choose. A bigger instance allows more users to work with the application at the same time.

You get a one-month free trial with access to all CloudBeaver features. After the trial, billing is managed based on the
AWS pricing plan for the chosen instance size. You don’t need an extra license, as everything is handled through the AWS
Marketplace subscription.

> In rare cases, CloudBeaver AWS may request a license if access to the EC2 metadata service is restricted. This is
> often due to enforced IMDSv2 policies by AWS. Since CloudBeaver runs inside a Docker container with a different network
> interface, it might be unable to communicate with the EC2 instance metadata. Refer to
> the [Troubleshooting](#troubleshooting) section for guidance on resolving this issue.

### Initial setup

After subscribing, navigate to `http://<EC2_IP>/` in your browser, where `<EC2_IP>` is the public IP of your EC2
instance. This will open the initial CloudBeaver configuration wizard, which guides you through the setup process.

> For more information on initial configuration, see [Server configuration wizard](Administration).

Specify Agreement ID during the initial configuration or after completing the wizard in **Settings ->
Administration -> AWS Settings -> Marketplace Configuration**. The Agreement ID is required for
[Domain Manager](Domain-Manager) functionality and for validating your Marketplace subscription in support cases.

> **Tip**: If you need assistance on how to find your Agreement ID, refer
> to [the official AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/marketplace-manage-subscriptions.html).

### CloudBeaver AWS updates

CloudBeaver AWS runs as a Docker Compose cluster on your EC2 instance. To update it manually, connect to your EC2 instance
via SSH or the instance console, and pull the desired Docker image.

> **Important**: CloudBeaver AWS uses Docker Compose to manage containers and volumes. Use Docker Compose for all update
> operations.

> Refer to the following documentation for additional guidance:
> 
> - [CloudBeaver AWS images and tags on Docker Hub](https://hub.docker.com/r/dbeaver/cloudbeaver-aws/tags)
> - [AWS EC2: Connecting via SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
> - [AWS key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
> - [Docker compose documentation](https://docs.docker.com/compose/)

## Support

For technical support with CloudBeaver AWS, submit a ticket through the DBeaver customer portal
on [dbeaver.com](https://dbeaver.com).

An administrator can click the **Tech Support** button in the CloudBeaver interface. This opens the ticket creation page
in the DBeaver customer portal.

In the ticket form:

1. Select **Technical support** as the ticket type
2. The **License** field will be populated automatically with your Agreement ID
3. Describe the issue and submit the request.

Alternatively, log into your account on the [DBeaver website](https://dbeaver.com/), navigate to **Profile -> Tickets**,
and create a new support ticket manually. If creating the ticket manually, make sure the Agreement ID is specified in
the License field.

> **Tip**: If you need assistance on how to find your Agreement ID, refer
> to [the official AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/marketplace-manage-subscriptions.html).

### Troubleshooting

CloudBeaver AWS installations from the AWS Marketplace may prompt for a license due to issues with EC2 metadata service
availability. This can happen when AWS policies enforce the use of IMDSv2 and restrict access to IMDSv1.

Since CloudBeaver runs inside a Docker container, it operates with a different IP address, which prevents it from
connecting to the EC2 metadata service using IMDSv2. As a result, CloudBeaver cannot verify that it was launched through
a Marketplace installation.

**Solution**: To resolve this, ensure your Docker container is run with the `--network host` option, which allows
CloudBeaver to access the EC2 metadata service by sharing the host's IP address.