<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Creating a new database connection](#creating-a-new-database-connection)
  - [Use the new connection wizard](#use-the-new-connection-wizard)
  - [Use the pre-configured connections](#use-the-pre-configured-connections)
  - [Use the template connections](#use-the-template-connections)
  - [Use the Cloud Explorer](#use-the-cloud-explorer)
- [Configuring connection settings](#configuring-connection-settings)
  - [Credential saving options](#credential-saving-options)
  - [Expert settings](#expert-settings)
  - [Additional settings](#additional-settings)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
  - [Manage access permissions](#manage-access-permissions)
<!-- END doctoc -->


### Creating a new database connection

CloudBeaver provides multiple methods to set up a connection. To create a connection, do one of the following:

#### Use the new connection wizard

To establish a new connection, follow these steps:

1. Initiate new connection:
    - Click the `+` button in the top menu.
    - Select **New Connection** from the dropdown options.

    ![](images/connection_management/initiate-new-connection.png)

2. Select the appropriate driver from the available options.

    > **Note**: If no driver is available for your database, you may need
    > to [create a custom driver](Drivers-Management#create-a-custom-driver). By default, some drivers require [downloading](Drivers-Management#download-binary-files).
    > If a driver is missing, you’ll see a warning message.

3. Enter all necessary details in the form fields provided. For detailed steps on filling out these fields, refer to
   the [section below](#configuring-connection-settings).

    ![](images/connection_management/enter-details.png)

4. Test the connection (optional):
    - Click the **Test** button to ensure the connection parameters are correct.

5. After confirming all details, click the **Create** button.

6. Access and modify connection:
    - The new connection will appear in the connection navigator menu.
    - To edit the connection details, click the context button next to the connection name and choose
     **Edit Connection**.

    ![](images/connection_management/access-and-modify-connection.png)

#### Use the pre-configured connections

Access these connections through `${WORKSPACE}/GlobalConfiguration/.dbeaver/data-sources.json`. They are always visible
in the [Database Navigator](Database-Navigator) and are not editable, as they are managed by administrators.

#### Use the template connections

To use and adjust template connections, refer to the guide available
in [Connection templates management](Connection-Templates-Management) article.

<!-- PRO versions: [EE, AWS, TE] start -->

#### Use the Cloud Explorer

Cloud connections are set up through your cloud service provider and automatically populated in your navigator tree,
based on configurations managed by the server administrator. For a comprehensive guide on configuring and managing cloud
connections, please refer to the [Cloud Explorer](Cloud-Explorer) article.

<!-- PRO versions: [EE, AWS, TE] end -->

### Configuring connection settings

In the **New connection** wizard, on the Main tab, you need to set all primary connection settings.

![](images/connection_management/enter-details.png)

Here's what you typically need to configure:

| Setting                                   | Description                                                                                |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| **Host**                                  | The address of your database server.                                                       |
| **Port**                                  | The port number used to connect.                                                           |
| **Database**                              | The name of the database you want to connect to.                                           |
| **Connection name**                       | A name you choose for this connection. It shows up in the Database Navigator.              |
| **Project**                               | Links the connection to a specific Project. You can choose between "Shared" and "Private". |
| **Description**                           | A short description of the connection.                                                     |
| **Authentication**                        | Choose the type of authentication the database requires.                                   |

#### Credential saving options

This table describes how credential options vary based on the project type:

| Project      | Option | Description                                                                 |
|--------------|--------|-----------------------------------------------------------------------------|
| **Private**  | Save credentials for the current user.              | These credentials will be used to make automatic connection. |
| **Shared**   | Save credentials for all users with access.         | These credentials will be used to make automatic connection for all users having access. For more details, see [Users](Users#connection-access) and [Teams](Teams#connection-management).       |

> **Note**: **Save credentials** checkbox ignored when using [Secret Providers](Secret-Providers).

#### Expert settings

| Setting                     | Description                                                                                                                                          |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Keep alive (in seconds)** | Sets the interval in seconds for sending signals to keep the connection active. Set to `0` to disable.                                               |
| **Auto commit**             | Automatically commits changes during a transaction if enabled. For more information, see [Auto and Manual commit](Auto-and-Manual-commit-modes)   |

> **Note**: The number and type of connection properties are very dependent on the driver.

#### Additional settings

When setting up a new connection, you may need to configure additional options:

| Additional tab                         | Description                                                            |
|----------------------------------------|------------------------------------------------------------------------|
| **Driver Properties**                  | Each driver has its own set of additional properties.                  |
| **[SSH Tunnel](SSH-Configuration)** | Configure an SSH tunnel if your database requires a secure connection. |
| **[SSL](SSL-Configuration)**        | Enable and configure SSL if your connection requires encryption.       |

> **Tip**: For secure database connections, store your SSH credentials in `data-sources.json` as follows:
> - **SSH Key**: Assign your SSH key to `connections.configuration.handlers.ssh_tunnel.properties.keyValue`.
> - **SSH Username**: Store your SSH username under `connections.configuration.handlers.ssh_tunnel.user`.

<!-- PRO versions: [EE, AWS, TE] start -->
#### Secure Storage with Secret Providers  

CloudBeaver supports various cloud-based secret providers to retrieve database credentials securely. For detailed setup instructions, see [Secret Providers](Secret-Providers).
<!-- PRO versions: [EE, AWS, TE] end -->

<!-- PRO versions: [CE, EE, AWS] start -->

#### Manage access permissions

In the Community, Enterprise and AWS Editions, you can manage access permissions for a database: 

1. Initiate the creation of a new database connection as an administrator.
2. Find the **Project** dropdown menu and select **Shared** project.
3. Complete the necessary fields based on the selected type of credentials.
4. Go to **Access** tab, click **Edit**, check the box next to their names and click the **Add** button.

    ![](images/connection_management/manage-access.png)

To manage access permissions for a database, ensure the **Enable private connections** setting is configured correctly
in the **Server configuration** settings:

- If **Enable private connections** is turned on, switch the project mode to **Shared** from the dropdown menu of the
  Project settings to access the **Access** tab.
- If **Enable private connections** is turned off, the **Access** tab is available by default.

> **Note**: For Private projects, credentials saved during connection creating or database login are stored permanently
> for the current user. For Shared projects, credentials saved while creating a connection are available to all users
> with access, but if saved during login, they are retained only for the current session.

<!-- PRO versions: [CE, EE, AWS] end -->