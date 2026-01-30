<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [How to use](#how-to-use)
  - [Session details](#session-details)
<!-- END doctoc -->

The **Session Manager** in CloudBeaver allows you to view and search for active database sessions.

## Supported databases

- **Altibase**
- **Amazon Redshift**
- **Db2 for LUW**
- **Exasol**
- **Greenplum**
- **MariaDB**
- **Microsoft SQL Server**
- **MongoDB**
- **MySQL**
- **Oracle Database**
- **PostgreSQL**

## How to use

To open the **Session Manager**:

1. In the [**Database Navigator**](Database-Navigator), navigate to your desired database.

2. Right-click and select **Session Manager**.

![](images/session_manager/session-manager.png)

Once you have opened the **Session Manager**, you will have an ability to view all active database sessions.

To terminate a session, click the **Terminate Session** button ![](images/session_manager/terminate-session-button.png)
at the bottom of the **Session Manager** window.

### Session details

For more detailed information, click the context menu button on a session and select **Show in value panel** from the
context menu:

![](images/session_manager/session-manager-value-panel.png)

Available tabs:

- **Details**: Detailed information about the session. 
- **Query**: A summary of the SQL query associated with the session.