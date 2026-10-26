<!-- frontmatter client=Web description="Connect to XLSX files to query, filter, sort, and combine data with read-only access." -->
<!-- META products: [EE, AWS, GCP, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [XLSX Files driver connection](#xlsx-files-driver-connection)
  - [Open a file from Cloud Storage](#open-a-file-from-cloud-storage)
  - [Create a connection](#create-a-connection)
- [Features and capabilities](#features-and-capabilities)
  - [Advanced SQL query capabilities](#advanced-sql-query-capabilities)
  - [Structuring XLSX files with a schema](#structuring-xlsx-files-with-a-schema)
    - [Why use a DDL file](#why-use-a-ddl-file)
    - [How to create a DDL file](#how-to-create-a-ddl-file)
  - [Folder structure](#folder-structure)
  - [Internal database](#internal-database)
  - [Additional features](#additional-features)
<!-- END doctoc -->

This guide provides instructions on how to set up and use XLSX files with CloudBeaver. The **XLSX** driver allows you 
to work with XLSX data as if it were in a database. You can retrieve data and apply filters, sorting, and other
operations, even combining data from multiple files.

> **Important:** When using the **XLSX** driver, all connected XLSX files are read-only. To make changes, you
> need to update the original files outside CloudBeaver.

## XLSX Files driver connection

This section describes two ways to set up a connection: opening a file from Cloud Storage or creating a connection using
the wizard.

> **Note**: The connection from Cloud Storage is temporary and will be removed when the session ends.

### Open a file from Cloud Storage

1. Open [**Cloud Storage**](Cloud-Storage), find the file you need, and double-click it.
2. In the dialog, select **Open as Database**.

The connection appears in the **File databases** folder in [Connections](Database-Navigator).

> You'll need to be logged in using the [Identity Provider](Authentication-methods) associated with your Cloud
> Storage.

### Create a connection

To create a connection in CloudBeaver, [use the new connection wizard](Create-Connection#create-a-new-connection), select the **XLSX** driver, and fill the following fields:

![](images/database/xlsx/xlsx-connection-page.png)

| **Field**                   | **Description**                               | **Options**                                                                                      |
|-----------------------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Configuration**           | Choose how to specify the connection details. | - **Manual**: Enter the database path manually. <br> - **URL**: Provide a connection URL.        |
| **Database**                | Enter the file/folder path.                   | Use the appropriate format for your cloud provider. For instance: `s3://AWS/files/path/example/` |
| **Connection name**         | Enter a custom name for your connection.      | Defaults to `XLSX@localhost`.                                                                    |
| **Project**                 | Select the [project](Create-Connection#manage-access-permissions) where this connection belongs.  | Default: **Private**.                                                                     |
| **Description**             | (Optional) Add details about this connection.                                                                                 |                                                                                           |
| **Keep alive (in seconds)** | Set how long the connection stays active.                                                                                     | Default: `0` (no timeout).                                                                |
| **Auto commit**             | Enable automatic transaction commits. See more details on [Auto and Manual commit modes](Auto-and-Manual-commit-modes).    | Enabled by default.                                                                       |
| **Read-only connection**    | Restrict the connection to read-only mode.                                                                                    | Optional checkbox.                                                                        |

For details on driver properties, see [File-based driver properties](File-based-driver-properties).

> **Tip**: When using the **folder** path in the **Database** field, CloudBeaver scans the directory up to two levels deep for supported
> files. If the folder contains multiple files, CloudBeaver organizes them into schemas based on their directory
> structure. For more information, see [folder structure](#folder-structure).

## Features and capabilities

### Advanced SQL query capabilities

The **XLSX** driver supports the full range of SQL queries:

- **Simple queries** (e.g., `SELECT * FROM table`): Data is read directly from the XLSX file.
- **Complex queries** (e.g., using `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`): When a complex query is executed for the
  first time, the driver imports the entire XLSX file into an [internal database](#internal-database) to enable advanced SQL functions.
  Subsequent queries run faster because the data is already imported into internal database.

> **Note**: If you want to join data from different files, they must be opened in the same connection. To do this, use a
> folder path instead of a single file when creating the connection.

### Structuring XLSX files with a schema

XLSX files don't include metadata about their structure, such as column names or data types. To enhance how CloudBeaver
interprets these files, you can define a schema using a DDL (Data Definition Language) file.

#### Why use a DDL file

A DDL file helps CloudBeaver interpret your data more accurately by defining:

- Column names
- Data types
- Optional indexes for better performance

#### How to create a DDL file

1. Create a `.ddl` file with the same name as your XLSX file, placing it in the same directory (e.g., `employees.xlsx` and
   `employees.xlsx.ddl`).
2. Write a schema using the `CREATE TABLE` statement:

```ddl
CREATE TABLE employees
(
    id         INTEGER,
    name       TEXT NOT NULL,
    age        INTEGER DEFAULT 30,
    department TEXT
);
```

If your XLSX file contains multiple sheets, you can define multiple `CREATE TABLE`
statements in a single DDL file, one for each worksheet. The table names in the DDL file should match the worksheet
names:

```ddl
CREATE TABLE employees
(
    id         INTEGER,
    name       TEXT NOT NULL,
    age        INTEGER DEFAULT 30,
    department TEXT
);

CREATE TABLE sales
(
    sale_id  INTEGER,
    product  TEXT,
    quantity INTEGER,
    price    DECIMAL(10, 2)
);
```

You can also use the `WITH` clause to set a data range - add `sheet`, `firstRow`, and `rowCount` to your `CREATE TABLE` statement:

```ddl
WITH (sheet = Sheet1, firstRow = 2, rowCount = 100)
```

- `sheet` - worksheet name to read from
- `firstRow` - row number to start reading from (default: 1)
- `rowCount` - maximum number of rows to read

> **Tip**: You can also set `firstRow` and `rowCount` in the [connection properties](File-based-driver-properties).
> DDL file settings take priority.

> **Important**: If the DDL file contains errors, CloudBeaver will ignore it.

### Folder structure

When working with a folder containing multiple XLSX files, CloudBeaver organizes them as follows:

| Folder structure        | Schema in CloudBeaver       |
|-------------------------|----------------------------------|
| Root files              | `Default` schema                 |
| Subfolder files         | Schema named after the subfolder |
| Files in deeper folders | Ignored                          |

> **Note**: Each file becomes a schema, and each sheet in a file becomes a table in that schema.

If your folder looks like this:

```
Data/
├── employees.xlsx
│   ├── Sheet1
│   ├── Sheet2
├── sales.xlsx
│   ├── SalesData
│   ├── Summary
└── Reports/
    ├── monthly.xlsx
    │   ├── January
    │   ├── February
    ├── yearly.xlsx
        ├── 2023
        ├── 2024
```

CloudBeaver will create:

- **Schema**: `Default`  
  **Tables**:  
  - `employees.Sheet1`  
  - `employees.Sheet2`  
  - `sales.SalesData`  
  - `sales.Summary`  

- **Schema**: `Reports`  
  **Tables**:  
  - `monthly.January`  
  - `monthly.February`  
  - `yearly.2023`  
  - `yearly.2024`

> **Tip**: To focus on specific files, consider selecting individual files or folders when configuring the connection.

### Internal database

When you execute a complex query (such as `WHERE`, `JOIN`, `GROUP BY`, or `ORDER BY`.), on an **XLSX** file for the first
time, the **XLSX** driver processes the data by importing it into a temporary internal SQLite database.

This internal database stores data temporarily on the server during your session and is cleared when session ends.

### Additional features

CloudBeaver provides additional features compatible with **XLSX** driver, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Export        | [Data Export](Data-export)                   |
| Data Visualization | [Visual Query Builder](Visual-Query-Builder) |
|                    | [Charts](Managing-Charts)                    |