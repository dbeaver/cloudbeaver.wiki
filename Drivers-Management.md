<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Driver Manager](#driver-manager)
  - [Create a custom driver](#create-a-custom-driver)
    - [Upload binary files](#upload-binary-files)
    - [Generic driver](#generic-driver)
    - [URL template](#url-template)
  - [Download binary files](#download-binary-files)
  - [Edit an existing driver](#edit-an-existing-driver)
    - [Restore default driver settings](#restore-default-driver-settings)
  - [Delete an existing driver](#delete-an-existing-driver)
  - [Filtering drivers](#filtering-drivers)
  - [Driver parameters](#driver-parameters)
- [Adding a new driver through server configuration](#adding-a-new-driver-through-server-configuration)
  - [Driver dependencies](#driver-dependencies)
  - [Registering the new driver in the server](#registering-the-new-driver-in-the-server)
    - [Configuration lines](#configuration-lines)
<!-- END doctoc -->

<!-- PRO versions: [CE] start -->
> **Note**: In Community Edition, configure drivers manually on the server. For instructions,
> see [Adding a new driver through server configuration](#adding-a-new-driver-through-server-configuration).
<!-- PRO versions: [CE] end -->

CloudBeaver includes a selection of built-in drivers, but not all are preloaded with `.jar` files. This keeps the
installation lightweight while allowing you to manage drivers as needed.

![](images/drivers_management/administration-drivers-management.png)

You can:

- [Download missing driver files](#download-binary-files) from official Maven and Git repositories if a listed driver isn’t fully installed.
- [Add a custom driver](#create-a-custom-driver) if the one you need isn’t included.

> **Important**: Only an administrator can perform these actions.

## Driver Manager

To begin adding a new driver, navigate to **Administration -> Driver Management**.

### Create a custom driver

1. Click **Create driver** to start adding a new driver.
2. In the form, select a driver from the **Driver Type** dropdown menu.
3. Fill in the necessary fields. For more details, see [Driver parameters](#driver-parameters).
4. Click **Create** to save the driver.

#### Upload binary files

After creating the driver, upload binary files:

1. Find your driver in the **Driver Management** list and select it.
2. Open the **Libraries** tab.
3. Select **Add file** to upload the required `.jar` files.
4. Confirm that the files appear in the table.
5. Click **Save**.

> Once the binary files are uploaded, you can [create a connection](Create-Connection).

![](images/drivers_management/driver-libraries.png)

#### Generic driver

The **Generic** driver allows you to connect to databases that do not have a predefined JDBC driver. It works with any
database that supports JDBC, giving you control to manually load the required JDBC library.

This driver is useful for connecting to custom or uncommon databases. It ensures flexibility in setting connection
parameters, but you must ensure that the JDBC driver you provide is fully compatible with the database to avoid issues
with connections or queries.

#### URL template

JDBC drivers use URLs to connect to databases, similar to web URLs. These URLs typically follow the
format `jdbc:vendor:host:port/database`. 

> **Example**: PostgreSQL database might use `jdbc:postgresql:localhost:5432/postgres`.

### Download binary files

If the required driver exists in the **Driver Management** list but its libraries haven’t been installed, you can
download them.

1. Go to **Settings -> Administration -> Server Configuration** and open the **Features** tab.
2. In the **Connections** group, enable **Allow drivers downloading** and select **Save**.
3. Open the **Libraries** tab of the required driver in **Administration -> Driver Management**.
4. Select a version from the main library's version dropdown. The installed version option includes **(installed)**
   after the version number.

   > **Tip**: Expand the chevron beside the main library to review its nested dependencies.

5. Select a package name to open its details popover with **Coordinates**, **Installed version**, and **Status**.
6. Check the **Already downloaded** and **To download** counts under **Package details**.
7. If you selected a different version, select **Download and apply**. To download the unchanged installed version
   again, select **Redownload**.

8. [Create a connection](Create-Connection).

### Edit an existing driver

1. Open the required driver in **Administration -> Driver Management**.

    ![](images/drivers_management/driver-editing.png)

2. Update the necessary fields. For more details, see [Driver parameters](#driver-parameters).

    > **Warning:** Changing the driver class will delete the existing driver.  

3. Go to the **Libraries** tab to manage driver files:
    - Remove old files.
    - Upload new ones.

4. Click **Save**.

#### Restore default driver settings

To reset a driver to its original settings:  

1. Open the required driver in **Administration -> Driver Management**.  
2. Click **Reset to default**.  

> **Note**: This option is only available for built-in drivers. Custom drivers cannot be restored to default.

### Delete an existing driver

> **Note**: This action removes only the driver reference from the configuration file. To delete the driver file itself,
> go to your [workspace](Workspace-Location) and remove it manually.

1. Open the **Driver Management** tab.
2. Locate the driver you want to delete in the list.
3. Check the checkbox next to the driver's name.
4. Click the **Delete** button to remove the driver.

> **Tip**: Instead of deleting a driver, you can disable it in the **Server Configuration** tab. For more details,
> see [Server configuration administration](Server-configuration-administration#disabled-drivers).

### Filtering drivers

You can filter drivers using three options:

- Search
- Custom/Default drivers
- Driver State (`Enabled`/`Disabled`/`All`)

To access filter options, click the filter button:

![](images/drivers_management/drivers-filters.png)

### Driver parameters

| Parameter            | Description                                                                                                                                                                                                                                                                                  |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Driver Name**      | The name you assign to the driver. This can be any descriptive name that helps you identify the driver among others.                                                                                                                                                                         |
| **Driver Type**      | Specifies the type of the driver used for connecting to the database. Users typically select the appropriate driver type based on the database being connected to. For unsupported databases, the **Generic** type is often used. For more information see [section](#generic-driver) below. |
| **Class Name**       | The fully qualified name of the Java class for the JDBC driver. This is the main class that Java uses to interact with the database. It can often be found in the driver's documentation or by inspecting the `.jar` file.                                                                   |
| **URL Template**     | A template for the database connection URL. If left empty, you must specify the JDBC URL manually for each connection. It's recommended to provide a template to simplify connection setup. For more information see [section](#url-template) below.                                         |
| **Default Port**     | The port number typically used by the database. This is optional and can be left blank if the port is non-standard or varies between installations.                                                                                                                                          |
| **Default Database** | The default database name to use for connections. This can simplify the setup process by pre-filling the database field when creating connections. Leave blank if no default database is applicable.                                                                                         |
| **Description**      | A brief explanation or notes about the driver. This is useful for adding contextual information, such as the database type, special requirements, or any custom configurations.                                                                                                              |

<!-- PRO versions: [CE] start -->
## Adding a new driver through server configuration

This section provides detailed instructions on how to add a new database driver through server configuration.

> **Tip**: To add a custom driver to the CloudBeaver Docker image, you must build from the source. Modify the source
> code to include your driver, rebuild the project, and then create a new Docker image using the Docker packager. Changes
> cannot be made directly in the Docker container.

### Driver dependencies

> **Note**: These operations require server access and should be performed by users with appropriate permissions.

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

### Registering the new driver in the server

To make the new driver available within the CloudBeaver platform, perform the following steps:

1. Open the file `server/bundles/io.cloudbeaver.resources.drivers.base/plugin.xml`.
2. Copy an existing driver configuration and adjust it for the new driver.

#### Configuration lines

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
  database-specific `plugin.xml` files on the CloudBeaver platform.
<!-- PRO versions: [CE] end -->