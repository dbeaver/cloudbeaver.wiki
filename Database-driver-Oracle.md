<!-- frontmatter client=Web description="Connect CloudBeaver to Oracle and configure connection, authentication, driver, and access settings." keywords="cloudbeaver oracle driver, oracle connection, oracle database" -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Connection settings](#connection-settings)
- [Main](#main)
  - [Configuration](#configuration)
    - [Authentication](#authentication)
- [Driver properties](#driver-properties)
- [SSH Tunnel](#ssh-tunnel)
  - [Access](#access)
  - [AI](#ai)
- [Connection details](#connection-details)
  - [Default connection view](#default-connection-view)
- [Advanced settings](#advanced-settings)
  - [Misc](#misc)
  - [Performance](#performance)
  - [Content](#content)
  - [Data](#data)
- [Initialization settings](#initialization-settings)
- [Supported objects](#supported-objects)
- [Additional features](#additional-features)
  - [Oracle specific support](#oracle-specific-support)
  - [Tools and integrations](#tools-and-integrations)
<!-- END doctoc -->


Connect to Oracle in CloudBeaver, configure the driver, and work with your database objects.

To get started, click **Connection** in the toolbar, select **New Connection**, then choose the driver that matches your
database: use 'Oracle (Legacy)' for versions `8.x`, `9.x`, `10.x` and 'Oracle' for version `11` and
later

> For information on the full workflow, see [Creating a connection](Create-Connection).

![](images/database/oracle/oracle-drivers.png)


## Connection settings

The connection dialog organizes settings into these entries:

| Entry                       | Description                                    |
|-----------------------------|------------------------------------------------|
| **Main**                    | Connection and authentication settings         |
| **Driver Properties**       | Oracle JDBC driver properties                  |
| **SSH Tunnel**              | SSH tunnel settings                            |
| **AI**                      | AI assistant and MCP server settings           |
| **Connection details**      | Connection identification and project settings |
| **Advanced settings**       | Oracle-specific connection options             |
| **Initialization settings** | Connection initialization options              |

## Main

![](images/database/oracle/oracle-connection-main.png)

### Configuration

Choose how to configure the connection, then enter the required values.

| Field             | Description                                          |
|-------------------|------------------------------------------------------|
| **Configuration** | Choose **Manual** or **URL**                         |
| **Host**          | Enter the Oracle server host; this field is required |
| **Port**          | Enter the Oracle server port; the default is `1521`  |
| **Database**      | Enter the database name                              |

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--


#### Secret parameters

CloudBeaver supports various cloud-based secret providers to retrieve database credentials. 

> **Note**: This tab is only available if **Enable Secret Management** is enabled in **Settings -> Administration ->
Server Configuration**. [Learn more](Configure-Secret-Providers)

-->
<!-- PRO versions: [EE, AWS, GCP] end -->

#### Authentication

| Field                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Authentication model** | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br> - [Username/password](Authentication-Database-Native)<br> - [Oracle Wallet](Authentication-Oracle-Wallet) ![](images/commercial.png 'Available only in PRO')<br> - [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) ![](images/commercial.png 'Available only in PRO')<br> - [Kerberos](Kerberos-Authentication) ![](images/commercial.png 'Available only in PRO') |
| **Save credentials**     | Saves credentials so all users with access to this connection can use them without entering them manually. [Learn more](Create-Connection#private-and-shared-connections)                                                                                                                                                                                                                                                                           |

> **Note**: Only administrators can change the driver properties and SSH tunnel settings.

## Driver properties

![](images/database/oracle/oracle-driver-properties.png)

Use the **Driver Properties** table to view and edit properties supplied through the Oracle driver metadata. The available
properties and values depend on the driver and server configuration.

## SSH Tunnel

CloudBeaver supports SSH connections to Oracle. For setup details, see [SSH configuration](SSH-Configuration)

![](images/database/oracle/oracle-secure-connections.png)

### Access

Control which users and teams can use this connection. Grant access by selecting the checkbox next to a user or team
name.

Switch to the [Shared](#connection-details) project to enable the **Access** tab.

![](images/database/oracle/oracle-access-managing.png)

> For information on managing users and teams, see [Users](Users) and [Teams](Teams).

### AI

Enable **Transfer information to AI vendor** to let the AI assistant use this connection's schema and data when
generating SQL suggestions.

![](images/database/oracle/oracle-ai-integration.png)

> **Note**: This tab is only available if **AI Integration** is enabled in **Settings -> Administration -> Server
Configuration**. For information on setting up AI integration,
> see [AI assistant setup](AI-Assistance-settings#ai-assistant-setup).

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--

You can also expose this connection as an MCP server for external AI clients. For setup details,
see [MCP server](Model-Context-Protocol-Server).

-->
<!-- PRO versions: [EE, AWS, GCP] end -->

## Connection details

Use these settings to identify and organize the connection:

| Field               | Description                                                   |
|---------------------|---------------------------------------------------------------|
| **Connection name** | Enter a connection name; this field is required               |
| **Project**         | Select the project for the connection                         |
| **Description**     | Enter a description                                           |
| **Connection type** | Select the connection type [Learn more](Connection-Types)  |

### Default connection view

> **Note**: This section is available only for shared connections. For details,
> see [Connection details](#connection-details).

| Option                  | Description                                                   |
|-------------------------|---------------------------------------------------------------|
| **Simple / Advanced**   | Sets the default view for this connection in the Connections. |
| **Show system objects** | Shows system objects in the Connections.                      |

> For more details on connection view, see [Simple and Advanced View](Simple-and-Advanced-View)

## Advanced settings

Configure the Oracle-specific connection options shown in this section.

### Misc

| Option                               | Description                                 |
|--------------------------------------|---------------------------------------------|
| **Service type**                     | Select the Oracle service type              |
| **Role**                             | Select the role for the connection          |
| **Set Username to OS_USER property** | Set the user name as the `OS_USER` property |

### Performance

| Option                                       | Description                                   |
|----------------------------------------------|-----------------------------------------------|
| **Use metadata queries optimizer**           | Optimize metadata queries                     |
| **Use RULE hint for system catalog queries** | Add the `RULE` hint to system catalog queries |
| **Simple constraint reading query**          | Use a simple query to read constraints        |
| **Use UNION for table metadata reading**     | Use `UNION` when reading table metadata       |
| **Search metadata in synonyms**              | Include synonyms when searching metadata      |

### Content

| Option                              | Description                                                                             |
|-------------------------------------|-----------------------------------------------------------------------------------------|
| **Show only connected user schema** | Show only the connected user's schema                                                   |
| **Hide empty schemas**              | Hide schemas without objects                                                            |
| **Always show `DBA` objects**       | Always show `DBA` objects                                                               |
| **Always use `DBA_*` views**        | Use `DBA_*` views where available when reading metadata, and fall back to `ALL_*` views |
| **Use `SYS` schema prefix**         | Use `SYS.` in metadata queries; otherwise, use view names without an explicit schema    |

### Data

| Option                                    | Description                                                                                             |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Show DATE values specifically as DATE** | Show Oracle `DATE` values as `DATE` instead of `TIMESTAMP`; requires date/time formatting to be enabled |

## Initialization settings

Use these settings when CloudBeaver initializes the connection:

| Field                             | Description                                      |
|-----------------------------------|--------------------------------------------------|
| **Keep-alive interval (seconds)** | Set the interval for keeping the connection open |
| **Auto-commit mode**              | Set the default auto-commit mode                 |
| **Read-only connection**          | Open the connection in read-only mode            |
| **Default catalog**               | Set the default catalog                          |
| **Default schema**                | Set the default schema                           |

## Supported objects

CloudBeaver lets you view and manage a wide range of Oracle objects:

- Schemas
    - Tables
        - Columns
        - Constraints
        - Indexes
        - Foreign Keys
        - Dependencies
        - References
        - Partitions
        - Triggers
        - Rules
        - Policies
    - Views
    - Materialized Views
    - Indexes
    - Sequences
    - Queues
    - Types
    - Packages
    - Procedures
    - Functions
    - Synonyms
    - Schema Triggers
    - Table Triggers
    - Database Links
    - Java
    - Jobs
    - Scheduler
      - Jobs
      - Programs
    - Recycle bin
- Global metadata
  - Types
  - Public Synonyms
  - Public Database Links
- Storage
  - Tablespaces
    - Files
    - Objects
- Security
  - Users
  - Roles
  - Profiles

> **Note**: Table elements like columns, indexes, and constraints appear in the Connections tree only if this
> option is enabled in [Connections settings](DB-Navigator-Settings-menu)

## Additional features

### Oracle specific support

| Category                           | Objects                                    |
|------------------------------------|--------------------------------------------|
| Security                           | Users, roles                               |
| Programmability                    | Packages, standalone procedures, triggers  |
| Storage and data organization      | Tablespaces, sequences, materialized views |
| Database links and external access | Synonyms, database links                   |
| Database management                | Jobs                                       |

### Tools and integrations

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data transfer      | [Data import](Data-import)                   |
|                    | [Data export](Data-export)                   |
| Session management | [Session manager](Session-Manager)           |
| Data visualization | [GIS guide](Working-with-spatial-GIS-data)   |
|                    | [ERD guide](Entity-Diagrams)                 |
| Query management   | [Query manager](Query-Manager)               |
|                    | [Query history](Query-History)               |
| SQL tools          | [Visual query builder](Visual-Query-Builder) |
| Administration     | [Audit logging](Audit-Logging)               |