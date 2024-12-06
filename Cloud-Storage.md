<!-- META products: [EE, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview) and [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Configure the Cloud storage](#configure-the-cloud-storage)
- [Work with SQL scripts](#work-with-sql-scripts)
<!-- END doctoc -->

### Overview
CloudBeaver provides the ability to use your cloud storage services through a web interface. Currently, we support Amazon Simple Storage Service and Google Cloud Storage. 

Within the file browser, you can interact with it like a regular file system, allowing you to: 
- upload new files to the bucket from your local storage;
- download files to your local storage;
- delete and rename files;
- drag-and-drop files between buckets and different file systems.

![File systems - operations](https://github.com/dbeaver/cloudbeaver/assets/139753579/1e6f23f1-5684-45ba-addc-82c4486c15a8)

### Configure the Cloud storage
To gain access to your storage, you should create a cloud configuration - [AWS](AWS-Settings) or [GCP](Google-authentication). 
<!-- PRO versions: [AWS] start -->
> **Tip:** In the CloudBeaver AWS Edition, you can use default instance credentials for Cloud Storage authentication.
> For more details, see [AWS Settings](AWS-Settings#aws-settings-for-default-instance-credentials).
<!-- PRO versions: [AWS] end -->
Then enable 'Cloud storage' in the Server configuration. Ensure that the relevant service (AWS, GCP) is also enabled.

![File systems - server configuration](https://github.com/dbeaver/cloudbeaver/assets/139753579/6b213700-883c-4f4c-b874-7a9df02d647d)

> **Tip:** For more information, see [Server configuration administration](Server-configuration-administration#services-integration)

Navigate to the Tools menu on the main page of the app. Check the 'Cloud storage' option.

![File systems - main page](https://github.com/dbeaver/cloudbeaver/assets/139753579/b388a731-17a1-4b57-a38d-c2f040b615f7)

And finally, to view your buckets, expand the file system tree. If you are not logged in under the required provider, a login window will appear. Use the preconfigured authentication. 

![File systems - authentication](https://github.com/dbeaver/cloudbeaver/assets/139753579/e5358503-543c-4120-9236-4deab9c8e0b5)

### Work with SQL scripts

The file type is recognized automatically. Only SQL scripts (.sql) could be opened in the app. Double-click on the file to open it in SQL editor. You can easily execute statements or make changes and save them directly to the cloud storage.

![File systems - scripts](https://github.com/dbeaver/cloudbeaver/assets/139753579/a95fd289-54c4-41da-9841-9e0d8ff7bf1a)