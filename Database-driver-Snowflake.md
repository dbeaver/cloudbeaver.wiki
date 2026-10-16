<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Connection settings](#connection-settings)
  - [Main](#main)
    - [Connection](#connection)
    - [Authentication](#authentication)
    - [Default connection view](#default-connection-view)
    - [Settings](#settings)
    - [Expert settings](#expert-settings)
    - [Connection name and description](#connection-name-and-description)
  - [Driver properties](#driver-properties)
  - [Secure connections](#secure-connections)
  - [Access](#access)
  - [AI](#ai)
- [Supported objects](#supported-objects)
- [Additional features](#additional-features)
  - [Snowflake specific support](#snowflake-specific-support)
  - [Tools and integrations](#tools-and-integrations)
<!-- END doctoc -->

Connect to Snowflake in CloudBeaver, configure the driver, and manage your database.

To get started, click **Connection** in the toolbar, select **New Connection**, then pick the **Snowflake** driver. For
details, see [Creating a connection](Create-Connection).

![](images/database/snowflake/snowflake-drivers.png)


## Connection settings

The connection dialog is organized into tabs. Here's what each one covers:

| Tab                   | Description                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------|
| **Main**              | Core connection settings: host, authentication, database list options, and expert settings. |
| **Driver properties** | Snowflake JDBC driver settings.                                                             |
| **SSH tunnel**        | SSH tunnel configuration.                                                                   |
| **Access**            | User and team access control for this connection.                                           |
| **AI**                | AI assistant and MCP server settings.                                                       |

### Main

![](images/database/snowflake/snowflake-connection-main.png)

#### Connection

| Field             | Description                                                                             |
|-------------------|-----------------------------------------------------------------------------------------|
| **Driver**        | Auto-filled based on the selected driver type.                                          |
| **Host**          | If you are connecting via host, enter the host address of your Snowflake database here. |
| **Port**          | Enter the port number for your Snowflake database. The default Snowflake port is `443`. |
| **Database**      | Enter the name of the Snowflake database you want to connect to.                        |

#### Authentication

| Field                | Description                                                                                                                                                                                                                                                                                                                             |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Authentication**   | Choose the authentication method for the connection:<br><br> - [Username/password](Authentication-Snowflake#usernamepassword)<br> - [Private key](Authentication-Snowflake#private-key)<br> - [Snowflake OAuth](Authentication-Snowflake#snowflake-oauth)<br> - [SSO (Deprecated)](Authentication-Snowflake#sso-deprecated) |
| **Save credentials** | Saves credentials so all users with access to this connection can use them without entering them manually. [Learn more](Create-Connection#private-and-shared-connections)                                                                                                                                                                 |

#### Default connection view

> **Note**: This section is available only for shared connections. For details,
> see [Connection name and description](#connection-name-and-description).

| Option                  | Description                                                            |
|-------------------------|------------------------------------------------------------------------|
| **Simple / Advanced**   | Sets the default view for this connection in the Connections.   |
| **Show system objects** | Shows system objects in the Connections.                        |

> For more details on connection view, see [Simple and Advanced View](Simple-and-Advanced-View)

<!-- PRO versions: [EE, AWS] start -->
<!--


#### Secret parameters

CloudBeaver supports various cloud-based secret providers to retrieve database credentials. 

> **Note**: This tab is available if **Enable Secret Management** is enabled in **Settings -> Administration ->
Server Configuration**. [Learn more](Configure-Secret-Providers)


-->
<!-- PRO versions: [EE, AWS] end -->

#### Settings

| Field          | Description                                                               |
|----------------|---------------------------------------------------------------------------|
| **Warehouse**  | Enter the name of the virtual warehouse to use for query execution.       |
| **Schema**     | Enter the name of the schema that contains your tables and views.         |

#### Expert settings

| Field                             | Description                                                                                     |
|-----------------------------------|-------------------------------------------------------------------------------------------------|
| **Keep-alive interval (seconds)** | Interval (seconds) for sending a signal to maintain the connection open during user inactivity. |
| **Auto-commit**                   | Determines if each SQL statement is committed automatically upon execution.                     |
| **Read-only connection**          | Prevents any write operations on this connection.                                               |
| **Default catalog**               | Specifies the default database to be selected once the connection is established.               |
| **Default schema**                | Indicates the default schema to be used within the selected database.                           |

#### Connection name and description

| Field               | Description                                                                                                            |
|---------------------|------------------------------------------------------------------------------------------------------------------------|
| **Connection name** | Assign a specific name to the connection for easier identification.                                                    |
| **Project**         | Choose where to store the connection:<br><br>- Private - only you can access it<br>- Shared - available to other users |
| **Description**     | Add descriptions for your connection for better understanding.                                                         |

### Driver properties

Adjust Snowflake JDBC driver settings that affect performance, compatibility, and connection behavior. Edit values
directly in the table, or add custom ones with **+ Add property**.

> For a full list of available properties, see
> the [Snowflake JDBC documentation](https://docs.snowflake.com/en/developer-guide/jdbc/jdbc-configure).

### Secure connections

CloudBeaver supports SSH connections to Snowflake. For setup details, see [SSH configuration](SSH-Configuration).

![](images/database/snowflake/snowflake-secure-connections.png)

### Access

Control which users and teams can use this connection. Grant access by selecting the checkbox next to a user or team
name.

Switch to the **Shared** project to enable the **Access** tab.

![](images/database/snowflake/snowflake-access-managing.png)

> For information on managing users and teams, see [Users](Users) and [Teams](Teams).

### AI

Enable **Transfer information to AI vendor** to let the AI assistant use this connection's schema and data when
generating SQL suggestions.

![](images/database/snowflake/snowflake-ai-integration.png)

> **Note**: This tab is only available if **AI Integration** is enabled in **Settings -> Administration -> Server
Configuration**. For information on setting up AI integration,
> see [AI assistant setup](AI-Assistance-settings#ai-assistant-setup).

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--

You can also expose this connection as an MCP server for external AI clients. For setup details,
see [MCP server](Model-Context-Protocol-Server).

-->
<!-- PRO versions: [EE, AWS, GCP] end -->

## Supported objects

CloudBeaver lets you view and manage a wide range of Snowflake objects:

- Databases
  - Schemas
    - Tables
      - Columns
      - Unique Keys
      - Foreign Keys
      - References
    - Views
    - Materialized Views
    - Procedures
    - Sequences
    - Stages
    - Pipes
    - Streams
    - Tasks
  - Data types

> **Note**: Table elements like columns, indexes, and constraints appear in the Connections tree only if this
> option is enabled in [Connections settings](DB-Navigator-Settings-menu)

## Additional features

### Snowflake specific support

| Category         | Feature                                                             |
|------------------|---------------------------------------------------------------------|
| Task management  | Automate workflows with **Tasks** and **Streams**.                  |
| Access control   | Role-based Access Control (RBAC).                                   |

### Tools and integrations

| Category           | Feature                                   |
|--------------------|-------------------------------------------|
| Data Transfer      | [Data Import](Data-import).            |
|                    | [Data Export](Data-export).            |
| Data Visualization | [ERD guide](Entity-Diagrams)           |
| Administration     | [Audit logging](Audit-Logging)         |