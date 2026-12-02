<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, GCP, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Create a new connection](#create-a-new-connection)
  - [Access and modify connection](#access-and-modify-connection)
- [Configure connection settings](#configure-connection-settings)
  - [Private and shared connections](#private-and-shared-connections)
  - [Expert settings](#expert-settings)
  - [Additional settings](#additional-settings)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
  - [Manage access permissions](#manage-access-permissions)
  - [AI](#ai)
  - [Use pre-configured connections](#use-pre-configured-connections)
<!-- END doctoc -->


CloudBeaver provides multiple methods to set up a connection. To create a connection, do one of the following:

## Create a new connection

1. Initiate new connection:
    - Click the `+` button in the top menu.
    - Select **New Connection** from the dropdown options.

    ![](images/connection_management/initiate-new-connection.png)

2. Select the appropriate driver from the available options.

    > **Note**: If no driver is available for your database, you may need
    > to [create a custom driver](Drivers-Management#create-a-custom-driver). By default, some drivers require [downloading](Drivers-Management#download-binary-files).
    > If a driver is missing, you’ll see a warning message.

3. Enter all necessary details in the form fields provided. For detailed steps on filling out these fields, refer to
   the [section below](#configure-connection-settings).

    ![](images/connection_management/enter-details.png)

4. Test the connection (optional):
    - Click the **Test** button to ensure the connection parameters are correct.

5. After confirming all details, click the **Create** button.

### Access and modify connection

To edit the connection details, click the context button next to the connection name and choose **Manage -> Edit Connection**.

![](images/connection_management/access-and-modify-connection.png)

> For information on changing the password for the database account used by an active connection,
> see [Change database account password](Change-Database-Password).

<!-- PRO versions: [EE, AWS] start -->
<!--


## Use the Cloud Explorer

Cloud connections are set up through your cloud service provider and automatically populated in your Connections tree,
based on configurations managed by the server administrator. 

> For details on configuring and managing cloud connections, see the [Cloud Explorer](Cloud-Explorer).


-->
<!-- PRO versions: [EE, AWS] end -->

## Configure connection settings

In the **New connection** wizard, on the Main tab, you need to set all primary connection settings.

![](images/connection_management/enter-details.png)

Here's what you typically need to configure:

| Setting                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Host**                  | The address of your database server.                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Port**                  | The port number used to connect.                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Database**              | The name of the database you want to connect to.                                                                                                                                                                                                                                                                                                                                                                                         |
| **Connection name**       | A name you choose for this connection. It shows up in the Connections.                                                                                                                                                                                                                                                                                                                                                                   |
| **Project**               | Links the connection to a specific Project. You can choose between "Shared" and "Private".                                                                                                                                                                                                                                                                                                                                               |
| **Description**           | A short description of the connection.                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Connection type**       | Assigns environment-specific behavior and a color to the connection. For details, see [Connection types](Connection-Types).                                                                                                                                                                                                                                                                                                           |
| **Authentication**        | Choose the type of authentication the database requires. <br><br> Some databases provide **Session credentials**, which let users authenticate to the database with credentials associated with their CloudBeaver sign-in. The option appears when the selected driver's authentication model supports it and a compatible session credential provider is available. <br> ![](images/connection_management/session-credentials.png) |

### Private and shared connections

Each connection belongs to a project - either **Private** or **Shared**. Private connections are only visible to you.
Shared connections are managed by the administrator and accessible to multiple users or teams.

The project type also affects how credentials are saved:

| Project      | Option                                         | Description                                                                                                                                                                                     |
|--------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Private**  | Save credentials for the current user.         | These credentials will be used to make automatic connection.                                                                                                                                    |
| **Shared**   | Save credentials for all users with access.    | These credentials will be used to make automatic connection for all users having access. For more details, see [Users](Users#connection-access) and [Teams](Teams#connection-management). |

> **Note**: **Save credentials** checkbox ignored when using [Secret Providers](Secret-Providers).

### Expert settings

| Setting                     | Description                                                                                                                                          |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Keep alive (in seconds)** | Sets the interval in seconds for sending signals to keep the connection active. Set to `0` to disable.                                               |
| **Auto commit**             | Automatically commits changes during a transaction if enabled. For more information, see [Auto and Manual commit](Auto-and-Manual-commit-modes)   |

> **Note**: The number and type of connection properties depend on the driver.

### Additional settings

When setting up a new connection, you may need to configure additional options:

| Additional tab                         | Description                                                            |
|----------------------------------------|------------------------------------------------------------------------|
| **Driver Properties**                  | Each driver has its own set of additional properties.                  |
| **[SSH Tunnel](SSH-Configuration)** | Configure an SSH tunnel if your database requires a secure connection. |
| **[SSL](SSL-Configuration)**        | Enable and configure SSL if your connection requires encryption.       |

### Secure Storage with Secret Providers


> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) edition only.

CloudBeaver supports various cloud-based secret providers to retrieve database credentials securely. For detailed setup instructions, see [Secret Providers](Secret-Providers).

### Manage access permissions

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

### AI

To use the connection with the AI assistant, enable **Transfer information to AI Vendor** on the **AI** tab.

![](images/database/postgresql/postgresql-ai-integration.png)

> **Note**: This tab is only available if **AI Integration** is enabled in **Settings -> Administration -> Server
Configuration**. For information on setting up AI integration,
> see [AI assistant setup](AI-Assistance-settings#ai-assistant-setup).

### Use pre-configured connections

You can pre-configure database connections (datasources) in `data-sources.json` before the server starts - useful when
you deploy the server repeatedly and don't want to create connections manually in the UI each time. 

> For details, see [Configuring server datasources](Configuring-server-datasources).