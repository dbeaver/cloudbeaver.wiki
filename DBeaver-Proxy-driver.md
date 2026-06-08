<!-- frontmatter client=Web description="CloudBeaver Proxy driver: connect to CloudBeaver databases via JDBC. Includes URL format, driver setup, and supported operations." -->
<!-- META products: [EE, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) edition only.
<!-- START doctoc -->
#### Table of contents
- [Download](#download)
- [Set up DBeaver Proxy Driver](#set-up-dbeaver-proxy-driver)
  - [Connecting to the database](#connecting-to-the-database)
    - [JDBC URL](#jdbc-url)
    - [Properties](#properties)
    - [Driver class name](#driver-class-name)
- [Limitations](#limitations)
<!-- END doctoc -->

DBeaver Proxy Driver is a JDBC driver that allows third-party applications to connect to databases configured
in CloudBeaver. Instead of setting up multiple database drivers and handling complex authentication mechanisms, you
can connect to databases through a single proxy driver.

It is useful for:

- Users of **BI tools** like Tableau, JasperReports, Metabase, or BIRT who need to access databases managed in CloudBeaver.
- Developers who want to connect external applications to CloudBeaver-hosted databases without direct access to database credentials.

> See the [Tableau connection example](Connect-Tableau-to-a-database-using-DBeaver-Proxy-Driver).

## Download

The DBeaver Proxy Driver repository is available on [GitHub](https://github.com/dbeaver/jdbc-driver-upd). You can
download the latest version on the [releases page](https://github.com/dbeaver/jdbc-driver-upd/releases).

## Set up DBeaver Proxy Driver

1. [Download](#download) the driver.
2. Add the driver to your tool. You can configure the Proxy Driver in any JDBC-compatible tool by adding the `jar` files
   to the tool’s driver settings.
4. As an administrator, enable the Proxy Driver in **Settings -> Administration -> Server Configuration -> DBeaver Proxy
   Driver**.
5. Generate an API access token. See [Token generation](Generate-API-access-token) for details.

### Connecting to the database

To establish a connection, specify the following parameters:

#### JDBC URL

JDBC URLs for the DBeaver Proxy Driver follow this format:

```
jdbc:dbeaver-upd:<server-host>:<server-port>:<project>:<connection>
```

Where:

| Placeholder          | Description                        |
|----------------------|------------------------------------|
| `<server-host>`      | The server hostname or IP address. |
| `<server-port>`      | The server port.                   |
| `<project>`      | The project name. In CloudBeaver, the only available project is `Shared`.                    |
| `<connection>`       | The connection ID or the name of the database connection in CloudBeaver.               |

> To find the connection ID or name, right-click your database in [**Database Navigator**](Database-Navigator),
> select **Open**, and view the **ID** and **Name** in the opened window.

#### Properties  

**API token authentication:**:

- `dbeaver.token`: The Proxy Driver requires an [Access token](Generate-API-access-token) for authentication.

**User/password authentication:**:

- `dbeaver.user`: Specifies the username for authentication.  
- `dbeaver.password`: Specifies the password for authentication.  

> **Note**: Database-specific driver properties appear only after establishing a connection. 

#### Driver class name

Use the following driver class name - `com.dbeaver.jdbc.upd.driver.cloud.CloudProxyDriver`.

> **Note** In versions before 26.0 class name was `com.dbeaver.jdbc.upd.driver.UPDDriver`.

## Limitations

Currently, the driver supports only basic queries and database operations. It does not yet support:  

- Opening more than five connections.
- Editing **date/time values**.
- Performing **dump/restore operations**.
- Switching **schemas**.
- Handling **special data types** (e.g., `timestamp`, `arrays`).
- Executing **complex queries** (e.g., `JOIN` operations).