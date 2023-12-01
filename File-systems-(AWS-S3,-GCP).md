### Overview
CloudBeaver provides the ability to use your cloud storage services through a web interface. Currently, we support Amazon Simple Storage Service and Google Cloud Storage. 

Within the file browser, you can interact with it like a regular file system, allowing you to: 
- upload new files to the bucket from your local storage;
- download files to your local storage;
- delete and rename files;
- drag-and-drop files between buckets and different file systems.

![File systems - operations](https://github.com/dbeaver/cloudbeaver/assets/139753579/515e424c-7c1b-4575-88cb-99546e4ae09d)

### Configure the file system
To gain access to your storage, you should create a cloud configuration - [AWS](https://github.com/dbeaver/cloudbeaver/wiki/AWS-Settings) or [GCP](https://github.com/dbeaver/cloudbeaver/wiki/Google-authentication). 

Then enable 'File Systems' in the Server configuration. Ensure that the relevant service (AWS, GCP) is also enabled.

![File systems - server configuration](https://github.com/dbeaver/cloudbeaver/assets/139753579/c510ac9d-db41-48a4-8f53-4aaff445495a)

Navigate to the Tools menu on the main page of the app. Check the 'File systems' option.

![File systems - main page](https://github.com/dbeaver/cloudbeaver/assets/139753579/244bf74f-d31c-407a-b076-c6b92449b854)

And finally, to view your buckets, expand the file system tree. If you are not logged in under the required provider, a login window will appear. Use the preconfigured authentication. 

![File systems - authentication](https://github.com/dbeaver/cloudbeaver/assets/139753579/2bce6497-f5af-4256-8fa7-7b48f820dd63)

### Work with SQL scripts

The file type is recognized automatically. Only SQL scripts (.sql) could be opened in the app. Double-click on the file to open it in SQL editor. You can easily execute statements or make changes and save them directly to the cloud storage.

![File systems - scripts](https://github.com/dbeaver/cloudbeaver/assets/139753579/175664a3-1699-4f8d-aa0b-bb36eb5d1900)
