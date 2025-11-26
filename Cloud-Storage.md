<!-- frontmatter client=Web description="Manage files with CloudBeaver Cloud Storage. Upload, download, and organize files in AWS S3 and Google Cloud via web interface." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Configuration](#configuration)
- [Cloud storage](#cloud-storage)
  - [Work with SQL scripts](#work-with-sql-scripts)
  - [Work with data files](#work-with-data-files)
<!-- END doctoc -->

**Cloud Storage** lets you manage files and work with `.sql` scripts in [Amazon S3](https://aws.amazon.com/s3/)
and [Google Cloud Storage](https://cloud.google.com/storage/).

![](images/cloud-storage/Cloud-storage.png)

## Configuration


1. As an administrator, go to **Settings -> Administration -> Server Configuration**.
2. In the **Configuration** section, enable the relevant cloud service provider.
3. Save the changes.
4. Set up the cloud service provider:

    - [Cloud (AWS)](AWS-Settings)
    - [Cloud (GCP)](Google-authentication)

> **Tip**: Use preconfigured authentication, like [AWS OpenID](AWS-OpenID-Authentication), to simplify access.
> In the CloudBeaver AWS Edition, you can use default instance credentials. For more details,
> see [AWS Settings](AWS-Settings#aws-settings-for-default-instance-credentials).

## Cloud storage

After configuring your cloud provider, you can work with the data files. Navigate to **Tools -> Cloud Storage** to
access it.

In the **Cloud Storage** you can manage files like in a regular file system. Right-click a file or folder to open the
context menu and access options such as:

- Upload files from your local storage to a bucket.
- Download files to your local storage.
- Delete or rename files.
- Drag and drop files between buckets or file systems.

> **Tip**: Use the **Settings** button ![](images/settings-button.png) for additional configuration options. For more
> details, see the [Settings menu](DB-Navigator-Settings-menu).

### Work with SQL scripts

**Cloud Storage** allows you to work with `.sql` files. Double-click a file to open it in
the [SQL editor](SQL-Editor), where you can:

- View and edit the script.
- Execute SQL statements.
- Save changes directly back to **Cloud Storage**.

### Work with data files

You can also open and query data files stored in your cloud buckets, such as `.csv`, `.json`, `.xlsx`, `.xml`, and
`.parquet`. These files can be connected as data sources directly in CloudBeaver.

For details, see:

- [Multi Source](Database-driver-Files-MultiSource)
- [CSV](Database-driver-CSV)
- [JSON](Database-driver-JSON)
- [Parquet](Database-driver-Parquet)
- [XLSX](Database-driver-XLSX)
- [XML](Database-driver-XML)

> **Tip**: Files like `.csv`, `.json`, `.xlsx`, `.xml`, and `.parquet` opened from Cloud Storage using the **Open**
> button create **temporary Multi Source connections**. These connections disappear after you log out.

To create a permanent connection:

1. Click **Copy URI** for the file you need.

    ![](images/cloud-storage/create-permanent-connection-from-storage.png)

2. Create a [new connection](Create-Connection) and select the matching file type (for
   example, [CSV](Database-driver-CSV) or [JSON](Database-driver-JSON)).
3. Paste the copied URI into the **Database** field.