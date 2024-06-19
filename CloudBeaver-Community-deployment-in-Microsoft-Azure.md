<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Minimum requirements:](#minimum-requirements:)
- [Deployment](#deployment)
- [Setup and control options](#setup-and-control-options)
  - [CloudBeaver server manager](#cloudbeaver-server-manager)
  - [Version update procedure](#version-update-procedure)
<!-- END doctoc -->


## Minimum requirements:
* 2 CPUs
* 4GB RAM
* 100GB Storage (SSD recommended)

## Deployment

1. Log in to [Microsoft Azure Portal](https://portal.azure.com/) and navigate to **Azure -> Community images**.

![Alt text](images/cloud_deployment/Community-images-Azure.png)

2. Enter `cloudbeaver-ee` in the search field, select location, then the version, and press **Create VM**.

![Alt text](images/cloud_deployment/Azure-ce-choose-image-version.png)

3. Fill in the required fields:

![Alt text](images/cloud_deployment/Azure-ce-configure-instance.png)

- For field **Size** use recommended  [Minimum requirements](#minimum-requirements) resources for the best experience with this product.

- In the field **Inbound port rules** select 22, 80, and 443 ports.

![Alt text](images/cloud_deployment/Azure-port-rules.png)

- You must configure the SSH user as `ubuntu` proper server management, and enter your SSH key or specify an existing one.

![Alt text](images/cloud_deployment/Azure-configure-ssh.png)

That's all done. The other fields are not required.

## Setup and control options

### CloudBeaver server manager

`cloudbeaver` is a utility to manage a CloudBeaver server. Using this manager, you can start or stop the server, as well as update its version.

How to use manager:

1. Connect to your server through the terminal.
2. Enter `cloudbeaver` or `cloudbeaver help` to see the help menu.

### Version update procedure

The update occurs with the help of the [manager](#cloudbeaver-server-manager).

1. Connect to your server through the terminal.
2. Enter `cloudbeaver update list`
3. Choose the version you want to update.
4. Run this command: `cloudbeaver update %version%`