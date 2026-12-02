<!-- frontmatter client=Web description="Manage files with CloudBeaver Cloud Storage. Upload, download, and organize files in AWS S3 and Google Cloud via web interface." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Cloud configuration](#cloud-configuration)
  - [Amazon Web Services](#amazon-web-services)
  - [Google Cloud Platform](#google-cloud-platform)
- [Cloud storage](#cloud-storage)
  - [Work with SQL scripts](#work-with-sql-scripts)
  - [Work with data files](#work-with-data-files)
<!-- END doctoc -->

**Cloud storage** lets you manage files and work with `.sql` scripts in [Amazon S3](https://aws.amazon.com/s3/) and
[Google Cloud Storage](https://cloud.google.com/storage/).

![](images/cloud-storage/Cloud-storage.png)

## Cloud configuration


As an administrator, create AWS or Google Cloud configurations in **Settings -> Administration -> Clouds**.
You can create multiple configurations for the same provider. For information on creating and managing them, see [Cloud configurations](Cloud-Configurations).

1. Go to **Settings -> Administration -> Server Configuration**.
2. Enable **Cloud storage** to allow file management.
3. Save the changes.

> **Tip**: Cloud storage supports Pass-Through Authentication - once you log in with your identity provider, no
> additional credentials are needed to access cloud databases. For more details, see
> [Pass-Through Authentication](Pass-Through-Authentication).
> In the CloudBeaver AWS Edition, you can use default instance credentials.

### Amazon Web Services

Create an AWS cloud configuration and select its partition and regions.
For information on these settings, see [Configure AWS partitions and regions](Cloud-Configurations#configure-aws-partitions-and-regions).

For **Session Credentials**, configure an AWS-compatible identity provider.

For information on available providers, see [Authentication Methods](Authentication-methods).

### Google Cloud Platform

Create a Google Cloud configuration. If you use **Session Credentials**, configure **Google** as an identity provider.

> For setup instructions, see [Google authentication](Google-authentication).

## Cloud storage

Once an administrator has created a cloud configuration and enabled Cloud storage, navigate to **Tools -> Cloud storage** to
access it.

In the **Cloud storage** you can manage files like in a regular file system. Right-click a file or folder to open the
context menu and access options such as:

- upload files from your local storage to a bucket
- download files to your local storage
- delete or rename files
- drag and drop files between buckets or file systems

> **Tip**: Use the **Settings** button ![](images/icons/settings-button.png) for additional configuration options. For more
> details, see the [Settings menu](DB-Navigator-Settings-menu).

### Work with SQL scripts

Double-click a `.sql` or `.ddl` file to open its contents in a new [SQL Editor](SQL-Editor) tab. There, you can:

- view and edit the script
- execute SQL statements
- save changes directly back to **Cloud storage**
- download the script directly to **Cloud storage** [Learn more](SQL-Editor#download-sql-scripts)

### Work with data files

Double-click a `.csv`, `.json`, `.parquet`, `.xlsx`, or `.xml` file to choose how to open it:

- **Open as Database** creates a temporary file-based database connection and opens the file as a data source.
- **Open in SQL Editor** opens the file contents in a new SQL Editor tab.

For details, see:

- [Multi Format](Database-driver-Files-MultiSource)
- [CSV](Database-driver-CSV)
- [JSON](Database-driver-JSON)
- [Parquet](Database-driver-Parquet)
- [XLSX](Database-driver-XLSX)
- [XML](Database-driver-XML)

To create a permanent connection:

1. Click **Copy URI** for the file you need

    ![](images/cloud-storage/create-permanent-connection-from-storage.png)

2. Create a [new connection](Create-Connection) and select the matching file type (for example, [CSV](Database-driver-CSV) or [JSON](Database-driver-JSON))
3. Paste the copied URI into the **Database** field.