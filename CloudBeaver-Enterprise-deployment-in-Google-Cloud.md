<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Permissions](#permissions)
- [Deployment](#deployment)
  - [Deployment in Google Cloud interface](#deployment-in-google-cloud-interface)
    - [Step 1. Import CloudBeaver Enterprise Edition custom image on your GCP account](#step-1.-import-cloudbeaver-enterprise-edition-custom-image-on-your-gcp-account)
    - [Step 2. Create a new GCP Compute Engine instance from the imported image](#step-2.-create-a-new-gcp-compute-engine-instance-from-the-imported-image)
  - [Deployment with Google Cloud CLI](#deployment-with-google-cloud-cli)
- [Setup and control options](#setup-and-control-options)
  - [CloudBeaver Enterprise Edition server manager](#cloudbeaver-enterprise-edition-server-manager)
  - [Version update procedure](#version-update-procedure)
<!-- END doctoc -->

## Permissions 

You need to have a list of permissions like this in your project:

```
compute.images.create
compute.images.list

compute.disks.create
compute.disks.resize
compute.disks.use
compute.disks.list

compute.instances.reset
compute.instances.resume
compute.instances.setMetadata
compute.instances.start
compute.instances.stop
compute.instances.suspend
compute.instances.update
compute.instances.use
compute.instances.setServiceAccount
compute.instances.create
compute.instances.attachDisk

compute.subnetworks.use
compute.subnetworks.useExternalIp
compute.networks.use
compute.networks.useExternalIp

```

If you don't have them, contact your system administrator or project owner.

## Deployment

### Deployment in Google Cloud interface

To deploy CloudBeaver Enterprise Edition in Google Cloud Console interface, you need to import CloudBeaver Enterprise Edition custom image to your account using the image URI, and then create a new instance from the imported image.

#### Step 1. Import CloudBeaver Enterprise Edition custom image on your GCP account

1. Log in to your account in [Google Cloud Console](https://console.cloud.google.com/), navigate to **Compute Engine -> Images**, and click **[+] CREATE IMAGE**.

![Alt text](images/cloud_deployment/create_image.png)

2. Fill in the **Create an image** form:

- In the **Name** field write the image name in the following format: `cloudbeaver-ee-server-ubuntu/rhel-%version%`
- In the **Source** field select **Virtual disk (VMDK, VHD)**.
- If you are prompted to enable Cloud Build tools and grant permissions, do so.
- Copy the following URI `cloudbeaver-ee-server/` in the **Virtual disk file** field, click **BROWSE**, and select the version you need.

![Alt text](images/cloud_deployment/cloudbeaver-ee-disk-import.png)


That's all done. The other fields are not required.

3. Click **Create**. You may have to wait up to 15 minutes while the CloudBeaver Enterprise Edition server custom image imports to your account.

![Alt text](images/cloud_deployment/ee-build-image.png)


#### Step 2. Create a new GCP Compute Engine instance from the imported image

1. Open the tab **Images**, click on the name of the image that you just imported, and click on the **[+] Create instance** button.

![Alt text](images/cloud_deployment/ee-image.png)

2. Give your instance a name

3. In the **Machine configuration** section, make sure to pick a "Machine type" with recommended memory and cpu (1 CPUs and 4GB RAM) to run CloudBeaver server.

![Alt text](images/cloud_deployment/machine-type-e2-medium.png)

4. In the "Boot disk" section, click the "Change" button

5. From the "Custom images" tab, select the image that you just imported in the previous steps (cloudbeaver-ee-server-ubuntu/rhel-%version%) from the dropdown menu. Select a disk size of at least 100GB. When you are done, click on **Select**.

![Alt text](images/cloud_deployment/ee-boot-disk.png)

6. In the **Firewall** section, make sure to check the **Allow HTTP traffic** and **Allow HTTPS traffic** boxes so that your CloudBeaver server instance can be opened from internet.

7. Finally, click the **Create** button. After a few minutes, your Team Edition server instance should be up and running.

![Alt text](images/cloud_deployment/ee-boot-vm.png)

You can check that your instance is running correctly by copying and pasting the **External IP** address provided by GCP into your browser.


### Deployment with Google Cloud CLI

1. Log in to your account in [Google Cloud Console](https://console.cloud.google.com/), navigate to **Compute Engine** and click on **Activate Cloud Shell**.

![Alt text](images/cloud_deployment/terminal_button.png)

2. If you are prompted to authorize, do so.

3. In the terminal that opens, enter the following command:

```
gcloud beta compute instances create cloudbeaver-ee-server \  
--zone=us-central1-a \  
--machine-type=e2-medium \  
--tags=http-server,https-server \  
--image=https://www.googleapis.com/compute/v1/projects/dbeaver-public/global/images/cloudbeaver-ee-ubuntu-23-2-0 \  
--create-disk=auto-delete=yes \  
--boot-disk-size=100GB --boot-disk-device-name=cloudbeaver-ee-server  
```


Where:
- `zone` - Zone of the instances to create. You can choose this from [GCP zones](https://cloud.google.com/compute/docs/regions-zones)
- `machine-type` - Specifies the machine type used for the instances. (1 CPUs and 4GB RAM resources recommended)
- `tags` - These tags allow network firewall rules and routes to be applied to specified VM instances.
- `image` - Specifies the boot image for the instances. You can choose any of our public images.
- `create-disk=auto-delete=yes` - Creates and attaches persistent disks to the instances. This persistent disk will be automatically deleted when the instance is deleted.
- `boot-disk-size` - The size of the boot disk, is 100GB recommended.
- `boot-disk-device-name` - The name the guest operating system will see for the boot disk.

CloudBeaver Enterprise Edition GCP public image list:
- `https://www.googleapis.com/compute/v1/projects/dbeaver-public/global/images/cloudbeaver-ee-ubuntu-23-2-0`
- `https://www.googleapis.com/compute/v1/projects/dbeaver-public/global/images/cloudbeaver-ee-rhel-23-2-0`


You can change the parameters you need for deployment yourself. For detailed information on working with Google Cloud CLI, you can read the [documentation](https://cloud.google.com/sdk/gcloud/reference/beta/compute/instances/create).

## Setup and control options

### CloudBeaver Enterprise Edition server manager

`cloudbeaver` is a utility to manage a CloudBeaver Enterprise Edition server. Using this manager, you can start or stop the server, as well as update its version.

How to user manager:

1. Connect to your server through the terminal.
- If you use terminal in browser window:  
    Enter `sudo su - ubuntu`  after open terminal if you use Ubuntu version  
    Enter `sudo su - ec2-user`  after open terminal if you use RHEL version  
2. Enter `cloudbeaver` or `cloudbeaver help` to see the help menu.



### Version update procedure

The update occurs with the help of the [manager](#cloudbeaver-enterprise-edition-server-manager).

1. Connect to your server through the terminal.
2. Enter `cloudbeaver update list`
3. Choose the version you want to update.
4. Run this command: `cloudbeaver update %version%`