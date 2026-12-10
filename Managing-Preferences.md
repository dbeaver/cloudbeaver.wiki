<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Interface](#interface)
- [Data editor](#data-editor)
- [Connections](#connections)
- [Tools](#tools)
- [SQL Editor](#sql-editor)
- [Diagram](#diagram)
- [Administration](#administration)
  - [Query Manager](#query-manager)
  - [Logger](#logger)
- [Navigation tree](#navigation-tree)
<!-- END doctoc -->


You can configure how the application looks and works on two levels:

- [**Settings**](Settings) - managed only by administrators and applied to all users.
- [**Preferences**](Local-Preferences) - available to individual users and applied only to their own session.

Settings set the defaults for everyone, while Preferences let each user adjust the application to their needs.  
Preferences always override global ones for the current user.  

In the tables below you can see all available settings.  

> **Tip**: Use the **Admin only** column to understand which settings are global (Yes) or local (No).

## Interface

| Setting                    | Description                                                                               | Admin only | Variable values |
|----------------------------|-------------------------------------------------------------------------------------------|------------|-----------------|
| **Language**               | Sets the application's language.                                                          | No         |                 |
|                            | Available languages:                                                                      |            |                 |
|                            | - **English**                                                                             |            | `en`            |
|                            | - **Arabic**                                                                              |            | `ar`            |
|                            | - **French**                                                                              |            | `fr`            |
|                            | - **German**                                                                              |            | `de`            |
|                            | - **Italian**                                                                             |            | `it`            |
|                            | - **Japanese**                                                                            |            | `jp`            |
|                            | - **Korean**                                                                              |            | `ko`            |
|                            | - **Portuguese (BR)**                                                                     |            | `pt_BR`         |
|                            | - **Romanian**                                                                            |            | `ro`            |
|                            | - **Russian**                                                                             |            | `ru`            |
|                            | - **Simplified Chinese**                                                                  |            | `zh`            |
|                            | - **Spanish**                                                                             |            | `es`            |
|                            | - **Traditional Chinese**                                                                 |            | `tw`            |
|                            | - **Ukrainian**                                                                           |            | `uk`            |
|                            | - **Vietnamese**                                                                          |            | `vi`            |
| **Theme**                  | Application color theme. Available themes:                                                | No         |                 |
|                            | - **Light**                                                                               |            | `light`         |
|                            | - **Dark**                                                                                |            | `dark`          |
|                            | - **Device** (default)                                                                    |            | `system`        |
| **Multiple rows for tabs** | Show [SQL Editor](SQL-Editor) tabs in multiple rows instead of a single scrollable row | No         |                 |

> **Tip**: Variables are part of **Product settings parameters**. For more details,
> see [Product settings parameters](Product-configuration-parameters).

## Data editor

| Setting                     | Description                                                                                                                     | Admin only |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------|------------|
| **Show column description** | Shows column description in the [Data Editor grid](Data-editor).                                                             | No         |
| **Use locale formatting**   | Formats numbers and dates according to the selected locale. Affects data representation only - raw values are used for editing. | No         |
| **Default fetch size**      | Default number of rows to fetch.                                                                                                | No         |
| **Maximum fetch size**      | Maximum number of rows to fetch.                                                                                                | Yes        |

> **Tip**: Enable **Use OS formatting** to sync number and date formatting with your operating system settings automatically.

<!-- PRO versions: [EE, AWS] start -->
<!--

> You can restrict specific actions (for example, copy, edit, import, or
> export) using global permission settings. For details, see [Global permissions](Global-Permissions).

-->
<!-- PRO versions: [EE, AWS] end -->

## Connections

| Setting                      | Description                                                                                  | Admin only |
|------------------------------|----------------------------------------------------------------------------------------------|------------|
| **Disable "Find Database"**  | Disables the **Find Database** option from the [toolbar](CloudBeaver-overview#toolbar).   | Yes        |

## Tools

| Setting                | Description                                      | Admin only |
|------------------------|--------------------------------------------------|------------|
| **Disable log viewer** | Disables the ability to view logs for all users. | Yes        |
| **Disable Tools**      | Removes Tools menu from the top menu bar.        | Yes        |

## SQL Editor

| Setting                                     | Description                                                                                      | Admin only |
|---------------------------------------------|--------------------------------------------------------------------------------------------------|------------|
| **Enable SQL parameters**                   | Enables placeholders like `:paramName` in queries to specify dynamic values at execution time.   | No         |
| **Enable variables**                        | Enables variables like `${VAR_NAME}` in SQL scripts to specify dynamic values at execution time. | No         |
| **Autosave script files**                   | Automatically saves the script file one second after any changes.                                | No         |
| **Highlight white space characters**        | Highlight spaces, tabs, and other whitespace characters in the SQL Editor.                       | No         |
| **Blank line is statement delimiter**       | Defines how blank lines separate SQL statements. <br/>Options:                                  | No         |
|                                             | - **Always**: Blank lines separate SQL statements.                                               |            |
|                                             | - **Never**: Blank lines do not separate SQL statements.                                         |            |
|                                             | - **Smart**: The editor analyzes the following lines to determine whether a blank line separates statements. |            |
| **Import limit (KB)**                       | Sets the maximum file size that can be imported (in `KB`).                                       | No         |
| **Request dangerous queries confirmation**  | Warn before running `UPDATE` or `DELETE` queries without a `WHERE` clause.                       | No         |
| **Request DROP TABLE queries confirmation** | Warn before running any `DROP TABLE` query.                                                      | No         |
| **Completion engine**                       | Selects the engine used for [SQL auto-completion](SQL-Assist-and-Auto-Complete). Options:     | No         |
|                                             | - **Semantic** (default)                                                                         |            |
|                                             | - **Legacy**                                                                                     |            |
| **Insert table aliases**                    | Automatically inserts table aliases in the FROM clause of a SQL query. <br/>Options:             | No         |
|                                             | - **Disable**: Do not insert any aliases automatically.                                          |            |
|                                             | - **my_table mt**: Use a short alias for tables.                                                 |            |
|                                             | - **my_table AS mt**: Use the AS keyword with a short alias for tables.                          |            |
| **Use long object names**                   | Always use schema/catalog for object names.                                                      | No         |

> Read more about [SQL Editor](SQL-Editor).

## Diagram

| Setting                     | Description                                                                          | Admin only |
|-----------------------------|--------------------------------------------------------------------------------------|------------|
| **Max elements to display** | Sets the maximum number of elements (tables, columns, etc.) shown in the ERD viewer. | No         |

> Read more about [ERD viewer](Entity-Diagrams)

## Administration

### Query Manager

| Setting                                   | Description                                                                                                                                                                                                                                                                                                                   | Admin only |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| **Automatic history cleanup**             | Automatically deletes old query history once a day. If turned off, history is kept forever. Cleanup removes entire log files based on their last modification date, not individual records. A new log file is created on each server restart. Only complete files are deleted - partial cleanup inside files isn’t supported. | Yes        |
| **Days to store history**                 | Number of days to keep query history. Files older than the set number of days (based on last modification date) are deleted daily.                                                                                                                                                                                            | Yes        |
| **Number of days to retain record files** | Deletes record files once per day if they were last modified earlier than the specified number of days.                                                                                                                                                                                                                       | Yes        |
| **Skip metadata queries**                 | Prevents Query Manager from storing queries that the application executes to read database metadata.                                                                                                                                                                                                                          | Yes        |
| **Save records to a file**                | Saves query manager records to a file in the metadata folder (`/opt/workspace/.metadata`). Customize the path using a `.env` variable. [Read more](CloudBeaver-Enterprise-deployment-from-docker-compose#environment-file-configuration) about environment file configuration.  | Yes        |

> Read more about [Query Manager](Query-Manager).

### Logger

| Setting                                                      | Description                                                                                                                                                                                                                                                                                                                                                                                                         | Admin only |
|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| **Audit all API requests to the database** ![](images/commercial.png 'Available only in PRO') | Stores API call logs in the [Server database](Server-Database)) (`qm_api_call_log` table, QM schema). <br><br>Audit logs include: <br>- session ID and User ID <br>- [user](Users) creation, modification, and logout <br>- [resource manager](Resource-Manager) activity <br>- [S3/cloud storage](Cloud-Storage) actions <br>- all GraphQL and administration [API](Server-API-explorer) parameters | Yes        |
| **Audit log retention (days)** ![](images/commercial.png 'Available only in PRO')             | Number of days to keep API call logs. Older logs are deleted automatically once per day. <br><br>If the field is empty, logs are stored indefinitely.                                                                                                                                                                                                                                                               | Yes        |
| **Log GraphQL requests to console**                          | Enables detailed logging of GraphQL queries in the server log, including all provided variables.                                                                                                                                                                                                                                                                                                                    | Yes        |

> Sensitive information such as passwords, private keys, credentials, and tokens is never logged.

See also:

- [Audit logging](Audit-Logging)
- [Log viewer](Log-Viewer)
- [Log customization](Log-customization)
- [Log viewer configuration](Product-configuration-parameters#log-viewer) (server-side settings)

## Navigation tree

| Setting                      | Description                                                                                                             | Admin only |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------|------------|
| **Amount of nodes to load**  | Loads this number of child items in the Connections, scripts, and datasets. Default is `100`, maximum is `1000`. | No         |