<!-- META products: [EE, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview) and [Team](Getting-started-with-Team-Edition) editions only. For the Team Edition, all configurations can be performed through the Team Edition's web interface.
<!-- START doctoc -->
#### Table of contents
- [Drivers Management](#drivers-management)
  - [Creating a Custom Driver](#creating-a-custom-driver)
  - [Uploading Binary Files](#uploading-binary-files)
  - [Editing an Existing Driver](#editing-an-existing-driver)
  - [Filtering Drivers](#filtering-drivers)
<!-- END doctoc -->

# Drivers Management

This wiki guide provides a step-by-step instruction for managing drivers using the product interface, including creating a new custom driver and editing an existing one.

Before you start managing your drivers, it is important to note that administrative privileges are required. Only users with administrator rights can perform actions such as creating, editing, or deleting drivers.

## Creating a Custom Driver

![Custom Driver](https://github.com/dbeaver/cloudbeaver/wiki/images/drivers_management/administration-drivers-management.png)

Follow the steps below to create a new custom driver:

1. Navigate to the `Administration` page of the interface.
2. Select the `Driver Management` tab.
3. Click on the `Add` button.
4. A form will appear in which you will have to fill in the necessary fields with the appropriate information.
5. Once completed, click `Create`.

Your new custom driver should now be successfully created.

## Uploading Binary Files

![Binary Files](https://github.com/dbeaver/cloudbeaver/wiki/images/drivers_management/driver-libraries.png)

In order to make your new driver functional, you will need to upload the `.jar` binary files. This is how you can do it:

1. Locate your newly created driver on the `Driver Management` table. 
2. You can filter for your custom drivers by checking the relevant checkbox in the table filters.
3. Click on your custom driver to open it.
4. Navigate to the `Libraries` tab.
5. Click `Upload Files`, then select your `.jar` files.
6. Confirm that your files have appeared in the table.
7. Click `Save`.

Once the binary files have been uploaded, your custom driver will be ready to use. Whenever you need to access it, it can be selected from the driver list.

## Editing an Existing Driver

![Editing Driver](https://github.com/dbeaver/cloudbeaver/wiki/images/drivers_management/driver-editing.png)

You can also edit any existing driver. By following these the steps:

1. Open the desired driver from the `Driver Management` table.
2. Modify the fields as required.
3. Click `Save` to preserve your changes.

Your driver is now updated and can be continued to be used with the modified settings.

Please note: Ensure you have the appropriate permissions and are aware of the potential impact before proceeding with these modifications.

## Filtering Drivers

Drivers have 3 available filters:
* Search
* Custom/default driver
* Driver state (enabled/disabled/all)

In order to see all filters, you must click a filter button:

![Driver Filters](https://github.com/dbeaver/cloudbeaver/assets/26230285/2e309ef4-a64b-4df5-827d-e1ef6a86c827)

Drivers can be disabled in the `Server configuration` tab