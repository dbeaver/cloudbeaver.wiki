<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Configuration](#configuration)
- [Cloud storage](#cloud-storage)
  - [Work with SQL scripts](#work-with-sql-scripts)
<!-- END doctoc -->

### Overview

**Cloud Storage** lets you manage files and work with `.sql` scripts in [Amazon S3](https://aws.amazon.com/s3/)
and [Google Cloud Storage](https://cloud.google.com/storage/).

### Configuration


1. As an administrator, go to **Settings -> Administration -> Server Configuration**.
2. In the **Configuration** section, enable the relevant cloud service provider.
3. Save the changes.
4. Set up the cloud service provider:

    * [Cloud (AWS)](AWS-Settings)
    * [Cloud (GCP)](Google-authentication)

> **Tip**: Use preconfigured authentication, like [AWS OpenID](AWS-OpenID-Authentication), to simplify access. For
> more details, see [Authentication methods](Authentication-methods).
> In the CloudBeaver AWS Edition, you can use default instance credentials. For more details,
> see [AWS Settings](AWS-Settings#aws-settings-for-default-instance-credentials).

### Cloud storage

After configuring your cloud provider, you can work with the data files. Navigate to **Tools -> Cloud Storage** to
access it.

![](images/cloud-storage/Cloud-storage.png)

In the **Cloud Storage** you can manage files like in a regular file system. Right-click a file or folder to open the
context menu and access options such as:

* Upload files from your local storage to a bucket.
* Download files to your local storage.
* Delete or rename files.
* Drag and drop files between buckets or file systems.

> **Tip**: Use the **Settings** button ![](images/settings-button.png) for additional configuration options. For more
> details, see the [Settings menu](DB-Navigator-Settings-menu).

#### Work with SQL scripts

**Cloud Storage** allows you to work with `.sql` files. Double-click a file to open it in
the [SQL editor](SQL-Editor), where you can:

* View and edit the script.
* Execute SQL statements.
* Save changes directly back to **Cloud Storage**.