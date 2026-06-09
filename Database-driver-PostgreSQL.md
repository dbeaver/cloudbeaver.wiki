<!-- frontmatter client=Web description="Learn how to set up and use PostgreSQL with CloudBeaver. Easily create a connection with the built-in postgres driver. " keywords="cloudbeaver postgresql driver download, postgres driver, cloudbeaver connect to postgresql, postgresql connection" -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Connection settings](#connection-settings)
  - [Main](#main)
    - [Connection](#connection)
    - [Authentication](#authentication)
    - [Default connection view](#default-connection-view)
    - [Role](#role)
    - [Database list](#database-list)
    - [SQL](#sql)
    - [Expert settings](#expert-settings)
    - [Connection name and description](#connection-name-and-description)
  - [Driver properties](#driver-properties)
  - [Secure connections](#secure-connections)
  - [Access](#access)
- [Supported objects](#supported-objects)
- [Additional features](#additional-features)
  - [PostgreSQL specific support](#postgresql-specific-support)
  - [Tools and integrations](#tools-and-integrations)
<!-- END doctoc -->


Connect to PostgreSQL in CloudBeaver, configure the driver, and manage your database.

To get started, click **Connection** in the toolbar, select **New Connection**, then pick the **PostgreSQL** driver. For
details, see [Creating a connection](Create-Connection).

CloudBeaver also supports PostgreSQL extensions such as **EDB**, **Google Cloud SQL for PostgreSQL** and
**Fujitsu Enterprise Postgres**. You must select the appropriate driver in the **Connect to a database** window for these extensions.

![](images/database/postgresql/postgresql-drivers.png)


## Connection settings

The connection dialog is organized into tabs. Here's what each one covers:

| Tab                      | Description                                                                                 |
|--------------------------|---------------------------------------------------------------------------------------------|
| **Main**                 | Core connection settings: host, authentication, database list options, and expert settings. |
| **Driver properties**    | PostgreSQL JDBC driver settings.                                                            |
| **SSH tunnel**           | SSH tunnel configuration.                                                                   |
| **SSL**                  | SSL certificate and encryption settings.                                                    |
| **Access**               | User and team access control for this connection.                                           |
| **AI** ![](images/commercial.png 'Available only in PRO') | AI assistant and MCP server settings.                                                       |

### Main

![](images/database/postgresql/postgresql-connection-main.png)

#### Connection

| Field             | Description                                                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Driver**        | Auto-filled based on the selected driver type.                                                                                          |
| **Configuration** | Choose whether you want to connect using a host or a URL.                                                                               |
| **Host**          | If you are connecting via host, enter the host address of your PostgreSQL database here.                                                |
| **JDBC URL**      | If you are connecting via URL, enter the URL of your PostgreSQL database here. This field is hidden if you are connecting via the host. |
| **Port**          | Enter the port number for your PostgreSQL database. The default PostgreSQL port is `5432`.                                              |
| **Database**      | Enter the name of the PostgreSQL database you want to connect to.                                                                       |

#### Authentication

| Field                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Authentication**     | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br> - [Username/password](Authentication-Database-Native)<br> - [PgPass](Authentication-PostgreSQL-Pgpass)<br> - [PostgreSQL Kerberos](Kerberos-Authentication) ![](images/commercial.png 'Available only in PRO')<br> - [AWS RDS IAM](AWS-IAM) ![](images/commercial.png 'Available only in PRO')<br> - [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) ![](images/commercial.png 'Available only in PRO') |
| **Save credentials**   | Saves credentials so all users with access to this connection can use them without entering them manually. [Learn more](Create-Connection#private-and-shared-connections)                                                                                                                                                                                                                                                                                                                        |

#### Default connection view

> **Note**: This section is available only for shared connections. For details,
> see [Connection name and description](#connection-name-and-description).

| Option                  | Description                                                            |
|-------------------------|------------------------------------------------------------------------|
| **Simple / Advanced**   | Sets the default view for this connection in the database navigator.   |
| **Show system objects** | Shows system objects in the database navigator.                        |

> For more details on connection view, see [Simple and Advanced View](Simple-and-Advanced-View)

<!-- PRO versions: [EE, AWS] start -->
<!--


#### Secret parameters

CloudBeaver supports various cloud-based secret providers to retrieve database credentials. 

> **Note**: This tab is only available if **Enable Secret Management** is enabled in **Settings -> Administration ->
Server Configuration**. [Learn more](Configure-Secret-Providers)


-->
<!-- PRO versions: [EE, AWS] end -->

#### Role

| Field         | Description                                                           |
|---------------|-----------------------------------------------------------------------|
| **User role** | Sets the role for this connection. All users connect with this role.  |

#### Database list

| Option                           | Description                                                                                                                                                                   |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Show all databases**           | Displays all databases in the [Database Navigator](Database-Navigator).                                                                                                    |
| **Show template databases**      | Displays template databases. This option is available when **Show all databases** is checked.                                                                                 |
| **Show unavailable databases**   | Show databases not available for connection in database list. This option is available when **Show all databases** is checked.                                                |
| **Read all data types**          | Reads all data types from the server.                                                                                                                                         |
| **Read table keys with columns** | Enable reading table constraints during the column reading stage to ensure accurate recognition of keys. Note that this setting may decrease metadata loading performance.    |
| **Replace legacy timezone**      | Replaces legacy timezone settings. Enable only if you need to connect with legacy timezones like **Europe/Kyiv** or **Asia/Calcutta**. Only these two timezones are affected. |

#### SQL

| Option                               | Description                                            |
|--------------------------------------|--------------------------------------------------------|
| **Show `$$` quote as string**        | Displays `$$` quotes as code blocks or strings.        |
| **Show `$tagName$` quote as string** | Displays `$tagName$` quotes as code blocks or strings. |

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

Adjust PostgreSQL JDBC driver settings that affect performance, compatibility, and connection behavior. Edit values
directly in the table, or add custom ones with **+ Add property**.

![](images/database/postgresql/postgresql-driver-properties.png)

> For a full list of available properties, see
> the [PostgreSQL JDBC documentation](https://jdbc.postgresql.org/documentation/use/).

### Secure connections

CloudBeaver supports SSH and SSL connections to PostgreSQL. For setup details, see:

- [SSH configuration](SSH-Configuration)
- [SSL configuration](SSL-Configuration)

![](images/database/postgresql/postgresql-secure-connections.png)

<!-- PRO versions: [EE, AWS] start -->
<!--


### AI

Enable **Transfer information to AI vendor** to let the AI assistant use this connection's schema and data when
generating SQL suggestions.

![](images/database/postgresql/postgresql-ai-integration.png)

> **Note**: This tab is only available if **AI Integration** is enabled in **Settings -> Administration -> Server
Configuration**. For information on setting up AI integration,
> see [AI assistant setup](AI-Assistance-settings#ai-assistant-setup).

<div></div>

> **Tip**: You can also expose this connection as an MCP server for external AI clients. For setup details,
> see [MCP server](Model-Context-Protocol-Server).


-->
<!-- PRO versions: [EE, AWS] end -->

### Access

Control which users and teams can use this connection. Grant access by selecting the checkbox next to a user or team
name.

Switch to the **Shared** project to enable the **Access** tab.

![](images/database/postgresql/postgresql-access-managing.png)

> For information on managing users and teams, see [Users](Users) and [Teams](Teams).

## Supported objects

CloudBeaver lets you view and manage a wide range of PostgreSQL objects:

- Databases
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
        - Foreign Tables
        - Views
        - Materialized Views
        - Functions
        - Sequences
        - Data types
        - Aggregate functions
    - Event Triggers
    - Extensions
    - Storage
        - Tablespaces
    - Roles
- Administer
    - Jobs

> **Note**: Table elements like columns, indexes, and constraints appear in the Database Navigator tree only if this
> option is enabled in [Database navigator settings](DB-Navigator-Settings-menu)

## Additional features

### PostgreSQL specific support

| Category            | Objects                                                    |
|---------------------|------------------------------------------------------------|
| Security            | Roles, policies                                            |
| Extensions          | PostgreSQL extensions                                      |
| Data organization   | Partitions                                                 |
| External data       | Foreign tables                                             |
| Database management | Dependencies, references, triggers, rules                  |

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