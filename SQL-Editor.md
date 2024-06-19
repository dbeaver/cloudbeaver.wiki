<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Shortcuts](#shortcuts)
- [Statement Execution](#statement-execution)
- [Script Execution](#script-execution)
- [Auto and Manual commit](#auto-and-manual-commit)
  - [Switching to Manual commit](#switching-to-manual-commit)
  - [Limitations of Rollback capabilities](#limitations-of-rollback-capabilities)
<!-- END doctoc -->


### Overview

SQL Editor supports autocomplete, syntax highlight, statement execution, script execution, and execution plan for some databases.

![](images/sql_editor/sql-editor.png)

### Shortcuts
| Shortcut                                                                                   | Description                             |
|--------------------------------------------------------------------------------------------|-----------------------------------------|
| <kbd>Ctrl+Enter</kbd>                                                                      | Execute SQL statement                   |
| <kbd>Ctrl+\</kbd> or <kbd>Ctrl+Shift+Enter</kbd>                                           | Execute SQL statement in new tab        |
| <kbd>Alt+X</kbd>                                                                           | Execute script                          |
| <kbd>Shift+Ctrl+E</kbd>                                                                    | Show execution plan                     |
| <kbd>Alt+T</kbd>                                                                           | Open SQL Editor in separate browser tab |
| <kbd>Shift+Ctrl+F</kbd>                                                                    | Format script                           |
| <kbd>Ctrl+Z</kbd> or <kbd>CMD+Z</kbd>                                                      | Undo                                    |
| <kbd>Ctrl+Y</kbd> or <kbd>Ctrl+Shift+Z</kbd> or <kbd>Shift+CMD+Z</kbd> or <kbd>CMD+Y</kbd> | Redo                                    |
| <kbd>Esc+Tab</kbd>                                                                         | Remove focus from the SQL Editor        |


### Statement Execution
Place the cursor on the line with the statement or select part of the script to execute the statement. Click on the **Run** icon in the left toolbar or use the <kbd>Ctrl+Enter</kbd> shortcut. The result of the statement execution will be shown under the script editor area. Results will be grouped (`Result - 1 <1>`, `Result - 1 <2>`) if statement execution is finished with more than one result.

![](images/sql_editor/sql-editor-script-results.png)

### Script Execution
Click on the **Script** icon in the left toolbar or use the <kbd>Alt+X</kbd> shortcut to execute the script. The summary result will be shown in the **Statistics** tab, and results will be shown in separate **Result** tabs.

![](images/sql_editor/sql-editor-script-executing.png)

### Auto and Manual commit

By default, all database connections in the SQL Editor operate in **Auto-commit** mode, meaning that changes are
automatically committed after each SQL statement is executed. To gain precise control over your transactions, you may
switch to **Manual commit** mode.

#### Switching to Manual commit

In **Manual commit** mode, you manually determine when to commit or rollback transactions. This mode is essential when
batch operations need to be treated as a single unit or when you need to inspect changes before making them permanent.

Here is a table outlining the actions and their corresponding icons in **Manual commit** mode:

| Action                      | Icon                                                      | Description                                                                                                          |
|-----------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Switch to manual commit** | ![](images/sql_editor/switch-to-manual-commit-button.png) | Click to open a menu for manual transaction control. You will need to **Commit** or **Rollback** changes explicitly. |
| **Commit**                  | ![](images/sql_editor/commit-button.png)                  | Click after executing SQL statements to save the changes to the database.                                            |
| **Rollback**                | ![](images/sql_editor/rollback-button.png)                | Click to revert changes made by your SQL statements, undoing current transaction changes.                            |
| **Switch to auto-commit**   | ![](images/sql_editor/switch-to-auto-commit-button.png)   | Click to return to **Auto-commit** mode, where changes are automatically committed.                                  |

> **Tip**: After committing in **Manual commit** mode, performing a **Refresh** is necessary to see the newly added data in the Result tab.

#### Limitations of Rollback capabilities

In database management, not all commands support rollback operations. It is crucial to understand that Data Definition
Language (DDL) commands—such as `CREATE`, `DROP`, or `ALTER` cannot be reversed with transactions for some databases.
This means that once these commands are executed, they cannot be reversed even in manual commit mode.

> **Important**: Always check the transaction support for the specific database you are working with to avoid
> irreversible operations.