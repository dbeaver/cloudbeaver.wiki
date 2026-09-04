<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported formats](#supported-formats)
- [Steps to import data](#steps-to-import-data)
- [Troubleshoot import issues](#troubleshoot-import-issues)
<!-- END doctoc -->


You can import data into CloudBeaver from various file formats. Start the import process from
the [Data Editor](Data-editor).

## Supported formats

CloudBeaver supports the following formats for data import:

- **CSV**
- **XML** ![](images/commercial.png 'Available only in PRO')
- **XLSX** ![](images/commercial.png 'Available only in PRO')

## Steps to import data

To import data to the CloudBeaver, follow these steps:

1. Select the table where you want to import data and click **Import** (![](images/import/data-import-button.png)) in the bottom toolbar.
2. Pick the format you need from the list of available options.

    ![](images/import/data-import-type-selection.png)

3. Upload the file from your local storage.

    ![](images/import/data-import-upload-the-file.png)

    > **Note**: The import runs in the background, so you can keep working without interruptions.

4. On the settings step, configure the import:

    ![](images/import/data-import-settings.png)

    | Setting                 | Description                                                                                                                                                                          |
    |-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **On duplicate key**    | Select how to handle rows that contain a primary key or unique key value already present in the target table. For details, see [Data import and replace](Data-Import-and-Replace) |
    | **Use bulk load**       | Use bulk loading for faster import. This setting disables **On duplicate key**                                                                                                       |
    | **Use transactions**    | Execute the import within a database transaction. If the import fails, all changes can be rolled back                                                                                |
    | **Open new connection** | Open a separate connection for the import so it doesn't interfere with other calls to the target database                                                                            |

    > **Note**: **On duplicate key**, **Use bulk load**, and **Use transactions** appear only when the target database or
    > driver supports them.

5. Check for a confirmation message indicating the import was successful.

## Troubleshoot import issues

If the import fails, check the following:

- Use a supported file format. For `CSV` files, use **comma delimiters**.
- Make sure the table structure (columns) in your file matches the target table.
- Ensure primary key values are **unique**. To handle duplicate values, select a method in the **On duplicate key** list.