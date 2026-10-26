<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Manage connection types](#manage-connection-types)
  - [Change connection type](#change-connection-type)
  - [Create, edit, and delete connection types](#create-edit-and-delete-connection-types)
    - [Connection type settings](#connection-type-settings)
  - [Default connection types](#default-connection-types)
    - [Comparison of default types](#comparison-of-default-types)
<!-- END doctoc -->


Connection types control how CloudBeaver behaves when working with a database. They help define
environment-specific behavior, such as:

- autocommit mode
- background color for easy environment recognition

You can assign a connection type when creating or editing a connection. Connection type colors appear in
the [Connections](Database-Navigator).

<!-- PRO versions: [EE, AWS] -->
> Administrators can also define custom types with their own settings and colors. 

![](images/connection_management/connection_types/colored-connections.png)

> **Important**: Connection types define the **default behavior** for all connections that use them. In particular,
> autocommit mode is inherited from the connection type unless you explicitly change the transaction mode for the active
> connection.

## Manage connection types

### Change connection type

> New connections use the **Development** type by default. Learn more about [Default connection types](#default-connection-types).

1. In the [Connections](Database-Navigator), open the context menu for a connection and select **Manage ->
   Edit Connection**.
 
    ![](images/connection_management/connection_types/edit-connection.png)

2. In the connection settings, select a value in the **Connection type** list.
 
    ![](images/connection_management/connection_types/connection-type-list.png)

3. Save the connection.

<!-- PRO versions: [EE, AWS] -->
> **Note**: To edit a connection created from [Cloud Explorer](Cloud-Explorer), first sign in with the authentication
> provider required by that connection.

### Create, edit, and delete connection types

1. Open **Settings -> Administration -> Connections -> Connection types**.
2. Choose an action:

    - **Create**: Select **Add**, enter a name and description, configure
      the [connection type settings](#connection-type-settings), and save.
    - **Edit**: Select a connection type, update its [settings](#connection-type-settings), and save. While editing
      **Development**, **Test**, or **Production**, select **Reset to default** to restore that type's default settings.
    - **Delete**: Select a custom connection type, select **Delete**, and confirm.
 
    ![](images/connection_management/connection_types/create-connection-type.png)

#### Connection type settings

When you [create or edit](#create-edit-and-delete-connection-types) a connection type, you can adjust the following
settings:

| Setting               | Description                                                                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Name**              | Display name shown in the UI                                                                                                                              |
| **Description**       | Short explanation of what this connection type is for                                                                                                     |
| **Light theme color** | Visual indicator used for connections of this type in the light theme                                                                                     |
| **Dark theme color**  | Visual indicator used for connections of this type in the dark theme                                                                                      |
| **Auto-commit**       | Enable autocommit mode as the default behavior. For information on transaction modes, see [Auto and manual commit modes](Auto-and-Manual-commit-modes) |

> **Note**: **Auto-commit** changes apply to a connection after you reconnect it.

> For information on pre-configured connections, see [Configuring server data sources](Configuring-server-datasources).

### Default connection types

CloudBeaver includes three built-in connection types:

- **Development** – for local use
- **Test** – for staging environments
- **Production** – for live databases

#### Comparison of default types

| Setting        | **Development** | **Test** | **Production** |
|----------------|-----------------|----------|----------------|
| **Autocommit** | On              | On       | Off            |