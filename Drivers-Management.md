<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Managing a new driver through user interface](#managing-a-new-driver-through-user-interface)
  - [Creating a custom driver](#creating-a-custom-driver)
  - [Uploading binary files](#uploading-binary-files)
  - [Editing an existing driver](#editing-an-existing-driver)
  - [Deleting an existing driver](#deleting-an-existing-driver)
  - [Filtering drivers](#filtering-drivers)
- [Adding a new driver through server configuration](#adding-a-new-driver-through-server-configuration)
  - [Driver dependencies](#driver-dependencies)
  - [Registering the new driver in the server](#registering-the-new-driver-in-the-server)
    - [Configuration lines](#configuration-lines)
<!-- END doctoc -->

### Overview

This guide provides step-by-step instructions for managing drivers, including creating, editing, and deleting drivers.

> **Important:** Only users with administrator rights can perform these actions.

### Managing a new driver through user interface

#### Creating a custom driver

![](images/drivers_management/administration-drivers-management.png)

Follow the steps below to create a new custom driver:

1. Navigate to the **Administration** page of the interface.
2. Select the **Driver Management** tab.
3. Click on the **Add** button.
4. A form will appear in which you will have to fill in the necessary fields with the appropriate information.
5. Once completed, click **Create**.

#### Uploading binary files

![](images/drivers_management/driver-libraries.png)

To make your new custom driver functional, you need to upload the `.jar` binary files. Follow these steps:

1. Locate your newly created driver in the **Driver Management** tab.
2. Click on your custom driver to open it.
3. Navigate to the **Libraries** tab.
4. Click **Upload Files** and select your `.jar` files.
5. Confirm that your files have appeared in the table.
6. Click **Save**.

Once the binary files are uploaded, your custom driver will be ready to use.

> **Tip:** For detailed instructions on creating a connection for your custom driver,
> see [Create Connection](Create-Connection).

#### Editing an existing driver

![](images/drivers_management/driver-editing.png)

You can edit any existing driver by following these steps:

1. Open the desired driver from the **Driver Management** tab.
2. Modify the fields as required.
3. Click **Save** to preserve your changes.

> **Note**: Ensure you have the appropriate permissions and understand the potential impact before proceeding with these
> modifications.

#### Deleting an existing driver

To delete an existing driver, follow these steps:

1. Open the **Driver Management** tab.
2. Locate the driver you want to delete in the list.
3. Check the checkbox next to the driver's name.
4. Click the **Delete** button to remove the driver.

#### Filtering drivers

You can filter drivers using three options:

- Search
- Custom/Default drivers
- Driver State (`Enabled`/`Disabled`/`All`)

To access all filter options, click the filter button:

![](images/drivers_management/drivers-filters.png)

> **Note:** Drivers can be disabled in the **Server configuration** tab. For more information,
> see [Server configuration administration](Server-configuration-administration#disabled-drivers).

<!-- PRO versions: [EE, TE] start -->

### Adding a new driver through server configuration

This section provides detailed instructions on how to add a new database driver through server configuration. 

> **Note:** These operations require server access and should be performed by users with appropriate permissions.

> **Tip:** To add a custom driver to the CloudBeaver Docker image, you must build from the source. Modify the source
> code to include your driver, rebuild the project, and then create a new Docker image using the Docker packager. Changes
> cannot be made directly in the Docker container.

#### Driver dependencies

Driver dependencies are managed within the server configuration. To add a new driver:

1. Navigate to the `server/drivers` directory.
2. Create a new folder for the driver you wish to add.
3. Copy the POM (Project Object Model) file from an existing driver configuration into the new folder.
4. Modify the POM file to reflect the new driver’s module name and dependencies.

PostgreSQL driver configuration example:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <artifactId>drivers.postgresql</artifactId>
    <version>1.0.0</version>
    <parent>
        <groupId>io.cloudbeaver</groupId>
        <artifactId>drivers</artifactId>
        <version>1.0.0</version>
        <relativePath>../</relativePath>
    </parent>

    <properties>
        <deps.output.dir>postgresql</deps.output.dir>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.2.20</version>
        </dependency>
        <dependency>
            <groupId>net.postgis</groupId>
            <artifactId>postgis-jdbc</artifactId>
            <version>2.5.0</version>
        </dependency>
    </dependencies>

</project>
```

#### Registering the new driver in the server

To make the new driver available within the CloudBeaver platform, perform the following steps:

1. Open the file `server/bundles/io.cloudbeaver.resources.drivers.base/plugin.xml`.
2. Copy an existing driver configuration and adjust it for the new driver.

##### Configuration lines

- **Resource Definition:**
  ```xml
  <resource name="drivers/driver-name"/>
  ```
  This line specifies that the folder `drivers/driver-name` contains the necessary JAR files for the driver.

- **Bundle ID:**
  ```xml
  <bundle id="drivers.driver-name"/>
  ```
  This line is required for enabling the driver configuration within the DBeaver platform.

- **Driver ID:**
  ```xml
  <driver id="generic:driver-name"/>
  ```
  This line enables the DBeaver driver in CloudBeaver. The driver ID should match the one specified in the
  database-specific `plugin.xml` files on the DBeaver platform.

<!-- PRO versions: [EE, TE] end -->