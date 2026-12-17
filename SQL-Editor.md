<!-- frontmatter client=Web description="Write and execute SQL scripts in CloudBeaver's web-based editor. Run queries, view results, save scripts, and manage databases in a browser." -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Getting started](#getting-started)
- [SQL Editor overview](#sql-editor-overview)
  - [Script panel](#script-panel)
  - [Results Panel](#results-panel)
  - [Toolbar](#toolbar)
  - [Active database](#active-database)
- [Query execution](#query-execution)
  - [Statement execution](#statement-execution)
  - [Script execution](#script-execution)
  - [Execution plan](#execution-plan)
- [SQL assist and auto-complete](#sql-assist-and-auto-complete)
- [Display multiple tab rows](#display-multiple-tab-rows)
- [Resource manager](#resource-manager)
- [Auto and Manual commit](#auto-and-manual-commit)
- [Dynamic parameters](#dynamic-parameters)
- [Download SQL scripts](#download-sql-scripts)
- [SQL Editor preferences](#sql-editor-preferences)
- [Shortcuts](#shortcuts)
<!-- END doctoc -->


With the SQL Editor in CloudBeaver, you can write and execute multiple SQL scripts within a single database connection,
save them as files, and reuse them later.

## Getting started

To start working with the SQL Editor, you have two options:

1. **Create a new SQL script**:
      - click **Open SQL Editor** button in the top toolbar. 

    > For more information about toolbar, see [Toolbar in CloudBeaver](CloudBeaver-overview#toolbar).

2. **Open recent SQL script**:
    - Select **Tools -> Show scripts** from the top toolbar.
    - A **Resource manager** window appears. Click any script to open it in a new tab. For more information
      see [Resource manager](Resource-Manager).

> **Note**: A connection is created when you open the first SQL editor tab. Additional tabs for the same database reuse
> that connection.

> **Tip**: Unsaved scripts use a different tab
> icon (![](images/icons/sql-script-temp.png)) than saved scripts (![](images/icons/sql-script.png)). If you see
> the console icon on a tab, the script hasn't been saved to the Resource Manager yet.

## SQL Editor overview

The SQL Editor contains the Script panel, the Result panel, and the Toolbar.

![](images/sql_editor/sql-editor.png)

### Script panel

The script panel is where you write, edit, and manage your SQL scripts. It includes standard text editing plus
SQL-specific features:

### Results Panel

The results panel shows query output in tabs. Each result tab is a [Data Editor](Data-editor) instance where you can
view and edit the returned data.

### Toolbar

The Toolbar in the SQL Editor is equipped with various buttons:

| Button name                                 | Icon                                                                        | Description                                                           | Additional resource                                   |
|---------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------|-------------------------------------------------------|
| **Execute SQL statement**                   | ![](images/icons/execute-statement.png)                | Executes the SQL statement.                                           |                                                       |
| **Execute SQL statement in new tab**        | ![](images/icons/execute-in-new-tab.png)              | Executes the SQL statement in a new tab.                              |                                                       |
| **Execute SQL script**                      | ![](images/icons/execute-sql-script.png)               | Executes all SQL statements in the script panel.                      |                                                       |
| **Explain execution plan**                  | ![](images/icons/execution-plan.png)                  | Provides a detailed explanation of the SQL execution plan.            | [Query Execution Plan](Query-Execution-Plan)       |
| **Show server output**                      | ![](images/icons/show-server-output.png)               | Displays the server-side output, specific to the database being used. | [Server Output](Server-Output)                     |
| **AI assistant** ![](images/commercial.png 'Available only in PRO')          | ![](images/icons/ai-smart-completion-button.png)                               | Generates SQL code based on natural language prompts.                 | [AI Smart Assistance](AI-Smart-Assistance)         |
| **Explain query with ai** ![](images/commercial.png 'Available only in PRO') | ![](images/icons/explain-query-using-ai.png)                                   | Translates your SQL into plain language.                              | [AI query explanation](AI-query-explanation)       |
| **Save**                                    | ![](images/icons/save.png)                             | Saves the current SQL script to a file.                               | [Saving Scripts](Resource-Manager#saving-a-script) |
| **Format SQL script**                       | ![](images/icons/format-sql-script.png)                | Formats the SQL script.                                               | [Formatting Guide](SQL-Formatting)                 |
| **Download SQL script**                     | ![](images/icons/download-sql-script.png)              | Downloads the SQL script.                                             | [Download SQL scripts](#download-sql-scripts)         |
| **Upload SQL script**                       | ![](images/icons/upload-sql-script.png)                | Uploads a SQL script from your local machine to the SQL Editor.       |                                                       |

### Active database
You can change the connection linked to the current SQL editor or switch the active database/schema from
the [main toolbar](CloudBeaver-overview#toolbar), without losing your SQL query.

- To change the connection, click **Active datasource**, then select the required connection from the connections tree.

    ![](images/sql_editor/Active-Connection-change.png)

- To change the active database or schema, click **Active catalog/schema**, then select the required schema from the
  dropdown list.

    ![](images/sql_editor/Active-Schema-Change.png)

> **Tip**: To quickly link the SQL editor to the connection currently in focus in
> the [Connections](Database-Navigator) (any object in the connection-table, folder, etc.), click **Link with
> editor** ![](images/icons/link-with-editor-button.png) or press <kbd>CTRL + SHIFT + ,</kbd> 
> (<kbd>CMD + SHIFT + ,</kbd> for macOS).

## Query execution

### Statement execution

Place the cursor on the line with the statement or select part of the script to execute the statement. Click on the
**Execute SQL statement** button (![](images/icons/execute-statement.png)) in the left toolbar or use the [shortcut](#shortcuts). The result of the statement execution will be
shown under the script editor area. Results will be grouped (`Result - 1 <1>`, `Result - 1 <2>`) if statement execution
is finished with more than one result.

![](images/sql_editor/sql-editor-script-results.png)

> **Tip**: To view results in a separate tab, click **Execute SQL statement in a new tab**
> (![](images/icons/execute-in-new-tab.png)) instead. This opens the result in a new tab below the editor.

### Script execution

Click on the **Execute SQL script** button (![](images/icons/execute-sql-script.png)) in the
left toolbar or use the [shortcut](#shortcuts) to execute the script. The summary result will be shown in the
**Statistics** tab, and results will be shown in separate **Result** tabs.

![](images/sql_editor/sql-editor-script-executing.png)

If a statement fails during script execution, choose how to continue:

| Action       | Description                                                                               |
|--------------|-------------------------------------------------------------------------------------------|
| **Stop**     | Stops the entire script execution                                                         |
| **Retry**    | Runs the failed statement again                                                           |
| **Skip**     | Skips the failed statement and continues with the next statement                          |
| **Skip all** | Skips the current and any subsequent failed statements and continues executing the script |

> **Note**: **Skip all** applies only to the current script run and resets when you run the script again. Cancelling the
> currently running query stops the entire script. Failed and skipped statements are marked in the SQL Editor.

![](images/sql_editor/sql-editor-script-error.png)

### Execution plan

Click **Explain execution plan** button (![](images/icons/execution-plan.png)) or use the [shortcut](#shortcuts) to
view the query plan if supported by the driver.

> See [Query execution plan](Query-Execution-Plan) for details.

## SQL assist and auto-complete

SQL Assist suggests SQL keywords, object names, and code snippets as you type.

> Read more in [SQL Assist and auto-complete](SQL-Assist-and-Auto-Complete).

## Display multiple tab rows

When many tabs are open, show them in multiple rows instead of scrolling:

1. Go to **Profile -> Preferences -> Interface**
2. Turn on the **Multiple rows for tabs** checkbox

    ![](images/sql_editor/multiple-tab-rows.png)

> **Tip**: Use this to avoid horizontal scrolling when many tabs are open.

## Resource manager

To manage SQL scripts on the server file system, use the [Resource Manager](Resource-Manager).

## Auto and Manual commit

By default, all database connections in the SQL Editor operate in **Auto-commit** mode.

> See more information on [Auto and Manual commit modes](Auto-and-Manual-commit-modes).

> To set the default mode for a connection, see [Connection types](Connection-Types).

## Dynamic parameters

You can use dynamic placeholders in SQL scripts:

- `:paramName` - bind parameters
- `${VAR_NAME}` - script variables

> To use these placeholders, make sure parameter and variable support is enabled in the SQL Editor settings.
> See [Managing preferences](Managing-Preferences#sql-editor).

## Download SQL scripts

Click **Download SQL script** (![](images/icons/download-sql-script.png)) to save the current
script to your local machine.

<!-- PRO versions: [EE, AWS] start -->
<!--

If [Cloud Storage](Cloud-Storage) is configured, you can also save the script directly to the cloud - the download
dialog will show cloud storage as an additional destination.

-->
<!-- PRO versions: [EE, AWS] end -->

## SQL Editor preferences

Use [SQL Editor preferences](Managing-Preferences#sql-editor) to control how queries are written, executed, and validated.

> You can configure SQL Editor settings in one of the following ways:
> 
> - **Settings -> Preferences** - for user-level preferences
> - **Settings -> Administration -> Settings -> SQL Editor** - for global settings, available to administrators only

## Shortcuts

You can use keyboard shortcuts to speed up your work in the SQL Editor. See the full list in
the [Shortcuts](Shortcuts#sql-editor) article.