<!-- frontmatter client=Web title="Clouds" description="Create and manage cloud configurations for AWS, Google Cloud, and Azure." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Manage cloud configurations](#manage-cloud-configurations)
  - [Create a configuration](#create-a-configuration)
    - [Configure AWS partitions and regions](#configure-aws-partitions-and-regions)
  - [Delete configurations](#delete-configurations)
<!-- END doctoc -->

Use **Clouds** to manage cloud configurations that store provider settings and authentication options for [Cloud Explorer](Cloud-Explorer)
and [Cloud Storage](Cloud-Storage). You can create multiple configurations, including more than one for the same
provider.

## Manage cloud configurations

> **Tip**: Clouds supports sessions credentials - once you log in with your identity provider, no
> additional credentials are needed to access cloud databases. For more details, see
> [Pass-Through Authentication](Pass-Through-Authentication).

1. As an administrator, go to **Settings -> Server Configuration -> Features -> Cloud** and select the checkboxes for the
   providers you plan to configure: **Cloud (AWS)**, **Cloud (Azure)**, or **Cloud (Google)**.
2. Go to **Settings -> Administration -> Clouds**.

The table shows each configuration's name, Cloud ID, provider, and enabled status.

![](images/cloud-explorer/clouds.png)

### Create a configuration

1. Click **Create cloud** to open the **Create cloud configuration** side panel.
2. Choose a provider: **AWS**, **Google Cloud**, or **Azure**.
3. Enter a **Name** and a unique **Cloud ID**. Start the ID with a letter or digit, and use only letters, digits, dots,
   underscores, and hyphens.
4. Complete the provider settings and choose an authentication method from the table below.
5. For AWS, [configure AWS partitions and regions](#configure-aws-partitions-and-regions).

    > **Note**: Cloud Explorer and Cloud Storage show AWS resources only in the regions selected for this configuration.

6. Click **Create**.

> The provider and Cloud ID are read-only after creation.

| Provider     | Authentication methods                           | Related articles                                                          |
|--------------|--------------------------------------------------|---------------------------------------------------------------------------|
| AWS          | Default, Access/Secret Keys, Session Credentials | [AWS IAM authentication](AWS-IAM) (Session Credentials)                |
| Google Cloud | File Authentication, Session Credentials         | [Google authentication](Google-authentication)                         |
| Azure        | Certificate, Client, Session Credentials         | [Microsoft Entra ID authentication](Microsoft-Entra-ID-authentication) |

#### Configure AWS partitions and regions

You can configure the AWS partitions and regions where your resources are located. This ensures the system connects to
the correct environment based on your selection.

![](images/aws/configure-aws-regions.png)

1. Open the **Regions** tab and select a **Partition**.
2. Select the checkboxes for one or more desired regions.

### Delete configurations

Select the checkbox next to each configuration you want to remove, click **Delete**, and confirm.