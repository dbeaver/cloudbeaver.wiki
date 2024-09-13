<!-- META products: [CE, EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Import process steps](#import-process-steps)
- [Import configuration details](#import-configuration-details)
<!-- END doctoc -->

In CloudBeaver, data import is accessible through the [Data Editor](Data-editor) when a table is open.

### Import process steps

1. Click the **Import** button to open a pop-up window for the import process.

   ![](images/import/data-import-button.png)

2. Choose the file type for import.

   ![](images/import/data-import-type-selection.png)

3. Choose the file from local storage and press **Import**.

   ![](images/import/data-import-upload-the-file.png)

4. Upon successful import, a confirmation message will appear.

   ![](images/import/data-import-confirmation-message.png)

### Import configuration details

The import process in CloudBeaver includes several key features and limitations:

- The Community Edition (CE) only allows for `CSV` files. Pro versions include `CSV`, `XLSX`, and `XML` files.

- In CloudBeaver Team Edition, data import is available to users with the roles of Editor, Manager, Developer,
  and Administrator.

- `CSV` files should be comma-delimited.

- The structure (DDL) of the uploaded table must match the existing table, specifically in terms of columns.

- Only unique primary key values are accepted to ensure data integrity and avoid duplicates.

- The import operation does not block the interface, allowing for continued work while the import is processed.

- The system currently supports uploading one file at a time.