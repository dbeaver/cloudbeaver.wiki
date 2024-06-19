<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Preferences](#preferences)
  - [Interface](#interface)
  - [Data viewer](#data-viewer)
  - [SQL Editor](#sql-editor)
  - [Tools](#tools)
<!-- END doctoc -->

### Overview

CloudBeaver provides extensive customization and management capabilities through its Preferences settings, allowing both
administrators and regular users to tailor the application according to their needs. To access these settings:

- **Administrators**: Navigate to **Settings -> Administration -> Preferences**.
- **Users**: 
  - Go to **Settings -> Preferences**.
  - Alternatively, navigate to **Profile -> Preferences**

### Preferences

Upon accessing the preference page, you will encounter the following settings for customization:

#### Interface

| Setting      | Description                                     | Admin only |
|--------------|-------------------------------------------------|------------|
| **Language** | Sets the application's language.                | No         |
|              | Available languages:                            |            |
|              | - **English**                                   |            |
|              | - **French**                                    |            |
|              | - **German**                                    |            |
|              | - **Italian**                                   |            |
|              | - **Japanese**                                  |            |
|              | - **Korean**                                    |            |
|              | - **Brazilian Portuguese**                      |            |
|              | - **Romanian**                                  |            |
|              | - **Russian**                                   |            |
|              | - **Simplified Chinese**                        |            |
|              | - **Spanish**                                   |            |
|              | - **Traditional Chinese**                       |            |
|              | - **Ukrainian**                                 |            |
| **Theme**    | Application color theme. <br/>Available themes: | No         |
|              | -**Light**                                      |            |
|              | -**Dark**                                       |            |

#### Data viewer

| Setting                        | Description                              | Admin only |
|--------------------------------|------------------------------------------|------------|
| **Disable Table presentation** | Disables the table view in Data Viewer.  | Yes        |
| **Disable Copy**               | Disables copying of data in Data Viewer. | Yes        |
| **Disable Edit**               | Disables editing of data in Data Viewer. | Yes        |
| **Default fetch size**         | Default number of rows to fetch.         | No         |
| **Maximum fetch size**         | Maximum number of rows to fetch.         | Yes        |
| **Minimum fetch size**         | Minimum number of rows to fetch.         | Yes        |

#### SQL Editor

| Setting                   | Description                                                                          | Admin only |
|---------------------------|--------------------------------------------------------------------------------------|------------|
| **Insert table aliases**  | Automatically inserts table aliases in the FROM clause of a SQL query. <br/>Options: | No         |
|                           | - **Disable**: Do not insert any aliases automatically.                              |            |
|                           | - **my_table mt**: Use a short alias for tables.                                     |            |
|                           | - **my_table AS mt**: Use the AS keyword with a short alias for tables.              |            |
| **Use long object names** | Always use schema/catalog for object names.                                          | No         |

> **Tip**: Read more about [SQL Editor](SQL-Editor).

#### Tools

| Setting           | Description                               | Admin only |
|-------------------|-------------------------------------------|------------|
| **Disable Tools** | Removes Tools menu from the top menu bar. | Yes        |