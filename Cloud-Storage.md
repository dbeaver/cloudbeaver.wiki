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


1. As an administrator, go to **Settings -> Administration -> Server Configuration**
2. In the **Configuration** section, enable the cloud providers you need: **Cloud (AWS)** or **Cloud (Google)**
3. Enable **Cloud storage** to allow file management
4. Save the changes.

> **Tip**: Cloud storage supports Pass-Through Authentication - once you log in with your identity provider, no
> additional credentials are needed to access cloud databases. For more details, see
> [Pass-Through Authentication](Pass-Through-Authentication).
> In the CloudBeaver AWS Edition, you can use default instance credentials.

### Amazon Web Services

To use Cloud storage with AWS, make sure:

- An AWS-compatible Identity Provider is configured. For available options, see [Authentication Methods](Authentication-methods).
- the AWS regions where your databases are located are selected [AWS Settings](AWS-Settings)

### Google Cloud Platform

To use Cloud storage with GCP, configure **Google** as an Identity Provider. 

> For setup instructions, see [Google authentication](Google-authentication).

## Cloud storage

Once you have configured your identity provider, you can work with the data files. Navigate to **Tools -> Cloud storage** to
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

**Cloud storage** allows you to work with `.sql` files. Double-click a file to open it in
the [SQL editor](SQL-Editor), where you can:

- view and edit the script
- execute SQL statements
- save changes directly back to **Cloud storage**
- download the script directly to **Cloud storage** [Learn more](SQL-Editor#download-sql-scripts)

### Work with data files

You can also open and query data files stored in your cloud buckets, such as `.csv`, `.json`, `.xlsx`, `.xml`, and
`.parquet`. These files can be connected as data sources directly in CloudBeaver.

For details, see:

- [Multi Format](Database-driver-Files-MultiSource)
- [CSV](Database-driver-CSV)
- [JSON](Database-driver-JSON)
- [Parquet](Database-driver-Parquet)
- [XLSX](Database-driver-XLSX)
- [XML](Database-driver-XML)

> **Tip**: Files like `.csv`, `.json`, `.xlsx`, `.xml`, and `.parquet` opened from Cloud storage using the **Open**
> button create **temporary Multi Format connections**. These connections disappear after you log out.

To create a permanent connection:

1. Click **Copy URI** for the file you need

    ![](images/cloud-storage/create-permanent-connection-from-storage.png)

2. Create a [new connection](Create-Connection) and select the matching file type (for example, [CSV](Database-driver-CSV) or [JSON](Database-driver-JSON))
3. Paste the copied URI into the **Database** field.