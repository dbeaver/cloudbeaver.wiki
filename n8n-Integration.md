<!-- frontmatter client=Web description="Connect CloudBeaver to n8n and automate database workflows. Execute SQL queries, select rows, insert data, update records, and delete data from your databases." -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
- [Connect CloudBeaver to n8n](#connect-cloudbeaver-to-n8n)
- [Available operations](#available-operations)
- [Example workflow](#example-workflow)
<!-- END doctoc -->


Connect CloudBeaver to n8n to automate your database workflows. Build workflows that execute SQL queries, select
rows, insert data, update records, and delete data across your configured connections.

The CloudBeaver node is a verified n8n community node. It lets your workflows run database operations through
CloudBeaver's GraphQL API.

![](images/n8n_integration/n8n-example-workflow.png)

## Prerequisites

Gather the necessary details before you build your workflow.

- Deploy CloudBeaver.

    > For instruction on deployment, see [CloudBeaver Deployment](CloudBeaver-Deployment).

- [Host n8n](https://docs.n8n.io/deploy/host-n8n).
- Create a CloudBeaver [access token](Generate-API-access-token) or use [local credentials](Local-Access-Authentication).
- Find your database connection ID.

    > **Tip**: To find your connection ID, right-click the database in the CloudBeaver [Database Navigator](Database-Navigator), select Open, and
    > copy the ID from the connection window.

## Connect CloudBeaver to n8n

Connect your node to your server:

1. Open your n8n workflow editor and click **+** in the top right to open the Nodes panel.
2. Search for `CloudBeaver` and install the node.

    ![](images/n8n_integration/install-cloudbeaver-node.png)

    > For more details, see [how to work with nodes](https://docs.n8n.io/build/understand-workflows/workflow-components/work-with-nodes) in the n8n documentation.

3. Choose an action and create credentials:

    1. Select your authentication type.
    2. Enter your CloudBeaver server URL.
    3. Provide your credentials or access token.
    4. Save your connection settings.

        ![](images/n8n_integration/create-n8n-connection.png)

    5. Click **Save** to test your connection. You'll see a `Connection tested successfully` message if it works.

    > Learn more on how to [create and edit credentials](https://docs.n8n.io/build/understand-workflows/create-and-edit-credentials).

## Available operations

- Execute SQL Query: run custom SQL statements.
- Select Rows: retrieve rows from a table without writing SQL.
- Insert Rows: add records to a table.
- Update Rows: modify existing records.
- Delete: remove rows, truncate a table, or drop a table.

## Example workflow

Use CloudBeaver to pull database records and feed them into other apps in your n8n pipeline.

1. Add a **Schedule Trigger** node to run your workflow automatically.
2. Connect the trigger node to the CloudBeaver node.
3. Configure the CloudBeaver node with your connection ID and target database name.
4. Add your query to the **SQL Query** field.
5. Click **Execute step** to test the query and preview the results.

Use the output from the CloudBeaver node in any downstream n8n node, for example to filter data, send notifications, or
trigger additional actions.

> For information on creating workflows, see the official [n8n documentation](https://docs.n8n.io/build).