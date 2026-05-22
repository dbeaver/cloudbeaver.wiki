<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [First access](#first-access)
- [Database navigator](#database-navigator)
- [Object editor](#object-editor)
- [Basic operations](#basic-operations)
  - [How to create the first connection](#how-to-create-the-first-connection)
  - [Object creation](#object-creation)
  - [Work with data](#work-with-data)
  - [Execute SQL queries](#execute-sql-queries)
<!-- END doctoc -->


This guide outlines the essential steps to quickly get started with CloudBeaver.

## First access

When you open CloudBeaver in your browser for the first time, you’ll land directly on the login page. After logging
in, you can start working with your databases right away.

![](images/cloudbeaver-window-overview.png)

> **Tip**: For a detailed understanding of CloudBeaver interface, refer to
> the [Application Window Overview](CloudBeaver-overview) article.

## Database navigator

After logging in, you’ll see the [Database Navigator](Database-Navigator). It’s your main panel for accessing and
managing databases.

![](images/database-navigator/navigator-view.png)

- To start, [create a connection](Create-Connection) to a database.

- To explore the database objects, click on the arrow next to a database name to expand and see tables, views, and other
metadata objects.

## Object editor

From the Database Navigator, you can open the [Object Editor](Database-Object-Editor) to explore and manage database
objects.

Double-click a table or other object to open it. The Object Editor provides detailed tabs for working with your data.

![](images/properties_editor/metadata-editor.png)

The Object Editor has three tabs to organize your work:

| Tab                           | Description                                                      | Reference article                         |
|-------------------------------|------------------------------------------------------------------|-------------------------------------------|
| **Properties**                | View and edit the properties of the database object.             | [Properties Editor](Properties-Editor) |
| **Data**                      | Open the Data Editor to manage table and view data.              | [Data Editor](Data-editor)             |
| **Diagram** ![](images/commercial.png 'Available only in PRO') | Visualize table relationships with Entity-Relationship Diagrams. | [Diagrams](Entity-Diagrams)            |

## Basic operations

Now let’s explore how to manage your data in CloudBeaver.

### How to create the first connection

After logging in, create your first database connection:

1. Click **New Connection** on the welcome page.

    ![](images/connection_management/initiate-new-connection.png)

2. Select your database type from the list.

3. Enter connection details:

    - Host.
    - Port.
    - Database name.
    - Database credentials.

4. Test the connection, then click **Finish**.

> **Tip**: For a full list of supported databases, see [Supported Databases](Supported-databases).

### Object creation

Create new objects like tables, views, or schemas using SQL scripts.

1. In the **Database Navigator**, locate your database.

2. Click **Open SQL Editor** button in the top toolbar.

    ![](images/sql_editor/sql-editor.png)

3. Write your SQL script:

    > **Example**:
    > 
    >    ```sql
    >    CREATE TABLE example_table (
    >        id INT PRIMARY KEY,
    >        name VARCHAR(100)
    >    );
    >    ```

4. Run the script:

    - Click the **Execute SQL Statement** button ![](images/sql_editor/toolbar_buttons/execute-sql-statement.png) or press
      <kbd>Ctrl+Enter</kbd> to run it and create the object.

> **Tip**: See more information on [SQL Editor](SQL-Editor).

### Work with data

1. **View and edit data**:

     - Double-click a table in the **Database Navigator**, or right-click it and select **Open**.
     - Edit data directly in the grid and click **Save**.

     ![](images/data_editor/data-editor.png)

2. **Insert new data**:

     - Click the **Add** button ![](images/data_editor/buttons/bottom_toolbar/add-button.png) to add new records.
     - Fill out the row and click **Save**.

3. **Delete data**:

     - Select rows and click the **Delete selected** button ![](images/data_editor/buttons/bottom_toolbar/delete-selected-button.png).
     - Confirm and save changes.

> **Tip**: See more information on [Data Editor](Data-editor).

### Execute SQL queries
1. In the **Database Navigator**, locate your database.

2. Click **Open SQL Editor** button in the top toolbar.

3. **Write your query**:

     1. In the [SQL Editor](SQL-Editor), type your SQL query. 
     
         > **Example**: `SELECT * FROM Album;`.

         ![](images/sql_editor/sql-editor-script-results.png)

         > **Tip**: Use **[AI SQL Assistance](AI-Smart-Assistance)** to improve your SQL scripts.

     2. Press <kbd>Ctrl+Enter</kbd> or right-click the query and click **Execute SQL Statement** button.

4. **View results**:

     - Results appear in the bottom panel of the **SQL Editor**.

> **Tip**: Want to work faster? Check out the list of available keyboard shortcuts in [Shortcuts](Shortcuts).