<!-- frontmatter client=Web description="Change a database account password from an active connection." keywords="database account password, password change, connection" -->
<!-- META products: [CE, EE, AWS, GCP, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [Change a database account password](#change-a-database-account-password)
<!-- END doctoc -->

<!-- version 26.3 -->

You can use an active connection to change its database account password.

An administrator must enable this feature in **Settings -> Administration -> Server Configuration ->
Security -> Enable database user password change**.

> **Note**: You must also have permission to edit the project data source, and the database driver must support password
> changes.

## Supported databases

- Exasol ![](images/commercial.png 'Available only in PRO')
- Greenplum ![](images/commercial.png 'Available only in PRO')
- MySQL
- Netezza ![](images/commercial.png 'Available only in PRO')
- [Oracle](Database-driver-Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- Redshift ![](images/commercial.png 'Available only in PRO')
- SAP HANA ![](images/commercial.png 'Available only in PRO')
- [Snowflake](Database-driver-Snowflake) ![](images/commercial.png 'Available only in PRO')
- SQL Server
- Vertica ![](images/commercial.png 'Available only in PRO')

## Change a database account password

1. Connect to the database.
2. Open the connection context menu and select **Security -> Change current database password**.
3. In the dialog, enter the password in the **Current password** box, then enter the new password in the
   **New password** and **Confirm password** boxes.
4. Submit the dialog.

After the password changes, CloudBeaver shows a notification, saves the new database account password in the
connection credentials, and disconnects the connection. The next connection uses the new password.