<!-- frontmatter client=Web search.boost=4 -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Data Editor interface](#data-editor-interface)
  - [Filter field](#filter-field)
  - [Left sidebar](#left-sidebar)
  - [Right sidebar](#right-sidebar)
  - [Bottom toolbar](#bottom-toolbar)
- [Check if a table is editable](#check-if-a-table-is-editable)
- [Sort, filter, and edit cells](#sort-filter-and-edit-cells)
- [View column information](#view-column-information)
- [Configure the data editor](#configure-the-data-editor)
<!-- END doctoc -->


The Data editor appears:

- as the **Data** tab of the [Database Object Editor](Database-Object-Editor), which is only available for tables and
  views;
- as the **Results** tab when you run a custom SQL query in [SQL Editor](SQL-Editor).

## Data Editor interface

The Data editor allows to view and edit data of a database table or view. The central part of the Data editor is the
data grid. The editor also
provides [filter field](#filter-field), [bottom toolbar](#bottom-toolbar), [left sidebar](#left-sidebar), [right sidebar](#right-sidebar)
and [cell context menu](#sort-filter-and-edit-cells):

![](images/data_editor/data-editor.png)

> See all Data Editor [shortcuts](Shortcuts#data-editor)

### Filter field

The top toolbar contains the following buttons:

| Button                                                           | Name                          | Description                                                                |
|------------------------------------------------------------------|-------------------------------|----------------------------------------------------------------------------|
| ![](images/data_editor/buttons/filters/apply-changes-button.png) | **Apply**                     | Applies filters/sorting from filter field.                                 |
| ![](images/data_editor/buttons/filters/reset-filters-button.png) | **Reset all filters/sorting** | Removes all filters and orderings applied to the data in the filter field. |

### Left sidebar

The left sidebar contains the following tabs:

| Button                                                        | Name                        | Description                                             |
|---------------------------------------------------------------|-----------------------------|---------------------------------------------------------|
| ![](images/data_editor/buttons/left_sidebar/table-button.png) | **Table**                   | Switches to the grid view of data.                      |
| ![](images/data_editor/buttons/left_sidebar/chart-button.png) | **Chart** ![](images/commercial.png 'Available only in PRO') | Switches to the [Chart view](Managing-Charts).       |
| ![](images/data_editor/buttons/left_sidebar/json-button.png)  | **JSON** ![](images/commercial.png 'Available only in PRO')  | Switches to the [JSON view](JSON-and-Document-View). |

### Right sidebar

The right sidebar contains the following tabs:

| Button                                                                  | Name                                  | Description                                                                                                                                     |
|-------------------------------------------------------------------------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/data_editor/buttons/right_sidebar/value-panel-button.png)    | **Value**                             | Opens [Value panel](Value-Panel).                                                                                                            |
| ![](images/data_editor/buttons/right_sidebar/grouping-button.png)       | **Grouping**                          | Opens [Grouping panel](Grouping-Panel) window tools.                                                                                         |
| ![](images/panels/references/references-panel-button.png)               | **References**                        | Opens the [References panel](References-Panel) with records related by foreign keys.                                                         |
| ![](images/data_editor/buttons/right_sidebar/result-details-button.png) | **Result Details**                    | Opens the [Result Details panel](Result-Details-Panel). The **Result Details** panel is compatible with specific databases such as BigQuery. |
| ![](images/data_editor/buttons/right_sidebar/sub-collection-button.png) | **Sub Collections** ![](images/commercial.png 'Available only in PRO') | Enables a hierarchical structure for data organization with specific databases such as Firestore.                                               |

> **Tip**: For more details on working with GIS data in right sidebar, see [Spatial data](Working-with-spatial-GIS-data)

### Bottom toolbar

The bottom toolbar provides the following buttons:

| Button                                                                          | Name                          | Description                                                                                                                                                                          |
|---------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/data_editor/buttons/bottom_toolbar/refresh-button.png)               | **Refresh**                   | Refreshes the whole results set, including all items that are not visible on the screen, while its dropdown option allows to customize the refresh frequency over a specific period. |
| ![](images/data_editor/buttons/bottom_toolbar/fetch-size-window.png)            | **Result-set fetch size**     | Displays the initial fetch number of rows in the result set on loading or refreshing.                                                                                                |
| ![](images/data_editor/buttons/bottom_toolbar/get-total-count.png)              | **Calculate total row count** | Calculates the total number of rows in the table.                                                                                                                                    |
| ![](images/data_editor/buttons/bottom_toolbar/add-button.png)                   | **Add new row**               | Adds a new empty row below the current row.                                                                                                                                          |
| ![](images/data_editor/buttons/bottom_toolbar/duplicate-button.png)             | **Duplicate current row**     | Copies the current rows and pastes the copy below the current row.                                                                                                                   |
| ![](images/data_editor/buttons/bottom_toolbar/delete-selected-button.png)       | **Delete current row**        | Colors the rows in focus in red to mark them for deletion.                                                                                                                           |
| ![](images/data_editor/buttons/bottom_toolbar/cancel-selected-button.png)       | **Cancel selected**           | Discards selected changes to the data.                                                                                                                                               |
| ![](images/data_editor/buttons/bottom_toolbar/save-button.png)                  | **Save**                      | Saves all unsaved changes to the data such as adding, duplicating, deleting rows, inline editing of values.                                                                          |
| ![](images/data_editor/buttons/bottom_toolbar/cancel-usaved-changes-button.png) | **Cancel**                    | Discards all unsaved changes to the data.                                                                                                                                            |
| ![](images/data_editor/buttons/bottom_toolbar/script-button.png)                | **Script**                    | Opens a window with the **Preview Changes** script.                                                                                                                                  |
| ![](images/data_editor/buttons/bottom_toolbar/export-button.png)                | **Export**                    | Opens the [Export](Data-export) wizard.                                                                                                                                           |
| ![](images/data_editor/buttons/bottom_toolbar/import-button.png)                | **Import**                    | Opens the [Import](Data-import) wizard.                                                                                                                                           |

> **Note**: Some of these buttons may be disabled if you are using a read-only connection, connecting to a read-only
> database, viewing the result of a complex query (such as a join on multiple tables), or working with a table that
> doesn't have a primary or unique key.

## Check if a table is editable

In the Data Editor grid, icons in the top left corner of a table show whether the data can be edited. They indicate
structural or connection-level constraints that affect data modification.

| Icon                                                 | Indicator                                                   | Description                                                                                                               |
|------------------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| ![](images/data_editor/no-unique-key-found.png)      | No unique key was found. Data modification is not possible. | The table lacks a unique key, restricting editing.                                                                        |
| ![](images/data_editor/unique-key-found.png)         | PRIMARY KEY `column_name`                                   | A unique key enables editing of the table.                                                                                |
| ![](images/data_editor/read-only-connection.png)     | Read-only connection.                                       | A read-only connection prevents any edits.                                                                                |

## Sort, filter, and edit cells

Every cell in the table has a context menu. Click the cell's context menu icon to open it. The menu includes the
following options:

| Menu item               | Description                                                                                  |
|-------------------------|----------------------------------------------------------------------------------------------|
| **Sorting**             | Sorts table data by the selected column. See the [Data Ordering](Data-Ordering) article.  |
| **Filters**             | Filters data based on specified conditions. See the [Data Filters](Data-Filters) article. |
| **Edit**                | Opens additional editing options.                                                            |
| **Show in value panel** | Displays the selected cell's content in the value panel.                                     |
| **Pin Column**          | Pins the selected column so it remains visible when scrolling horizontally.                  |
| **Unpin Column**        | Unpins the selected column.                                                                  |
| **Unpin All Columns**   | Removes pinning from all columns in the table.                                               |
| **Download**            | Available for `XML` and `JSON` cell data types. Downloads the cell content as a file.        |
| **Download and Upload** | Available for `BLOB` cell data types. Allows downloading and uploading cell content.         |

> CloudBeaver keeps your filters, sort order, and pinned columns for the current browser session. To
> reset this state, clear your browser cookies, open the table in a different browser, or remove the filters, sorting,
> and pinned columns manually.

## View column information

By default, CloudBeaver shows column descriptions (comments or metadata) in the data grid. If defined in the
database, the description appears below each column name in the table header.

> **Tip**: Columns that are part of a unique key are marked with a key icon in the column header. This lets you identify key
> columns at a glance directly in the data grid.

## Configure the data editor

You can configure the Data editor behavior in [Preferences](Managing-Preferences#data-editor).