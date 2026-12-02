<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Server information](#server-information)
- [Configuration](#configuration)
  - [Resource management](#resource-management)
  - [Secret Management](#secret-management)
- [Authentication settings](#authentication-settings)
- [Security](#security)
  - [Bind session to IP](#bind-session-to-ip)
- [Disabled drivers](#disabled-drivers)
<!-- END doctoc -->


The Server Configuration panel in CloudBeaver enables administrators to manage server settings important for the server.
The panel is structured into distinct sections, each dedicated to specific aspects of server management.

To access the Server Configuration, navigate as administrator to **Settings -> Administration -> Server Configuration**.

> **Tip**: To return to the main application, click **Connections** (the back arrow) in the Administration header.

![](images/server-configuration.png)

The sections within the Server Configuration include:

- **Server Information:** Specifies essential server details.
- **Configuration:** Manages general configurations.
- **Authentication Settings:** Controls the methods for authentication.
- **Security:** Manages the storage of credentials.
- **Disabled drivers**: Allows to disable specific drivers on the server.

> **Note**: The availability and specific options of the settings in the Server Configuration panel may vary between
> different versions of CloudBeaver.

## Server information

| Setting name                         | Description                                                                                                                    |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| **Server Name**                      | The name assigned to the server for identification purposes.                                                                   |
| **Allowed Server URLs**              | The URLs through which the server can be accessed. You can specify multiple server URLs separated by a new line.               |
| **Session lifetime**                 | Specify the duration, in minutes, for which a session remains active before expiring.                                          |
| **Force HTTPS mode**                 | Force HTTPS enforces secure connections across the entire application. [Learn more](Proxy-Configuration#force-https-mode)   |
| **Maximum API token lifetime, days** | Sets the maximum lifetime, in days, for user API tokens. [Learn more](Generate-API-access-token)                            |

## Configuration

| Setting name                   | Description                                                                     | Additional article                                                   |
|--------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------|
| **Enable private connections** | Allows users to create private connections that are not visible to other users. | [Anonymous access configuration](Anonymous-Access-Configuration) |
| **Connections simple view**      | Shows only basic information in new connections within the navigation tree.     | [Simple and advanced view](Simple-and-Advanced-View)             |
| **AI Integration** ![](images/commercial.png 'Available only in PRO')             | Enables AI-powered features throughout the application, including AI Chat, database object descriptions, intelligent SQL query optimization, and error correction. | [AI smart assistance](AI-Smart-Assistance)         |
| **AI MCP Server** ![](images/commercial.png 'Available only in PRO')             | Allows external AI clients to access database connections through CloudBeaver via MCP endpoints | [MCP](Model-Context-Protocol-Server); add servers for AI Chat: [External MCP servers](AI-Tools-and-MCP#external-mcp-servers) |
| **Allow drivers downloading** ![](images/commercial.png 'Available only in PRO')  | Enables downloading JDBC drivers from external sources (Maven, GitHub).                                                                                            |                                                       |
| **Cloud (AWS)** ![](images/commercial.png 'Available only in PRO')                | Enables AWS cloud services.                                                                                                                                        | [AWS Settings](AWS-Settings)                       |
| **Cloud (Azure)** ![](images/commercial.png 'Available only in PRO')              | Enables Microsoft Azure cloud services.                                                                                                                            | [Cloud Explorer](Cloud-Explorer)                   |
| **Cloud (Google)** ![](images/commercial.png 'Available only in PRO')             | Enables Google Cloud services.                                                                                                                                     | [Cloud Explorer](Cloud-Explorer)                   |
| **Cloud Storage** ![](images/commercial.png 'Available only in PRO')              | Enables cloud file systems (e.g. S3). Users can access files in cloud storages if they have appropriate permissions.                                               | [Cloud Storage](Cloud-Storage)                     |
| **DBeaver Proxy Driver** ![](images/commercial.png 'Available only in PRO')       | Adds DBeaver Proxy Driver protocol support. It allows using JDBC proxy to connect to databases accessible to DBeaver server.                                       | [DBeaver Proxy driver](DBeaver-Proxy-driver)                                                      |
| **SSH tunnels for databases**  | Enables SSH tunnels for secure database connections. When disabled, the SSH Tunnel tab is hidden and users can't create or use SSH-based connections.               | [SSH configuration](SSH-Configuration)                                                                                                      |
<!-- PRO versions: [EE, AWS] end -->

### Resource management

| Setting name                            | Description                                                                               | Additional article                           |
|-----------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------|
| **Enable Resource Manager**             | Activates the Resource Manager, allowing users to store and manage scripts on the server. | [Resource manager](Resource-Manager)      |

### Secret Management

| Setting name                                   | Description                                                                               | Additional article                                     |
|------------------------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------|
| **Enable Secret Management** ![](images/commercial.png 'Available only in PRO') | Enables Secret Management functionality.                                                  | [Secret Management](Configure-Secret-Providers)     |

## Authentication settings

The Authentication Settings section allows enabling various authentication methods that
can later be configured in the **Identity Provider** tab.
> **Tip**: For more information, see [Authentication methods](Authentication-methods).

## Security

| Setting name                             | Description                                                                                                                                                                               |
|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Save credentials**                     | Allows saving credentials for pre-configured databases.                                                                                                                                   |
| **Save users credentials**               | Allows saving credentials for non-admin users.                                                                                                                                            |
| **Enable database user password change** | Allows users to change database user passwords. This setting is disabled by default. For information on changing a password, see [Change database password](Change-Database-Password). |
| **Bind session to IP**                   | Binds user sessions to client IP addresses. For details, see [section below](#bind-session-to-ip).                                                                                        |

### Bind session to IP

Binding sessions to IPs links each user session to their client’s IP address. This prevents a stolen session cookie from
being reused from another network and makes account sharing harder.

This setting links a user session to the client’s IP address. If binding is enabled, users may be logged out when their
IP address changes (for example, behind `NAT` or when switching networks).

> You can also configure this option with the `CLOUDBEAVER_BIND_SESSION_TO_IP` environment variable.
> For more information, see [Environment variables configuration](CloudBeaver-Enterprise-deployment-from-docker-compose#environment-file-configuration).

| Value                         | Environment variable | Description                                                                                         |
|-------------------------------|----------------------|-----------------------------------------------------------------------------------------------------|
| **Enable**                    | `true`               | Always bind sessions to IP addresses                                                                |
| **Disable**                   | `false`              | Never bind                                                                                          |
| **Enable for databases.team** | `dbeaverDomains`     | Used only for `*.databases.team` deployments (generated by the [Domain Manager](Domain-Manager)) |

> **Note**: In Community Edition, this option can be configured only with the `CLOUDBEAVER_BIND_SESSION_TO_IP`
> environment variable (default is `false`).

## Disabled drivers

The Disabled Drivers section allows administrators to control the availability of database drivers on the server.

- **Search for the driver**: Enter the name of a specific driver in the search field to quickly locate it.
- **Disabling a driver**: Select the desired driver from the search results to disable it.
- **Enabling a driver**: To re-enable a disabled driver, click on the `X` next to its name in the list.
> **Tip**: For more information on how to manage these settings through the configuration file,
> see [Server configuration](Server-configuration#application-parameters).