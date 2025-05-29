<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Accessing the database](#accessing-the-database)
<!-- END doctoc -->

### Overview

All executed queries are stored in an internal H2 database.

H2 doesn’t support multiple active connections to the same embedded database. To avoid conflicts with the running
system, make a copy of the internal database and connect to that copy:

### Accessing the database

1. Create the target folder inside the container.

    ```bash
    docker compose exec cloudbeaver mkdir -p /opt/cloudbeaver/workspace/sample
    ```

2. Copy the database folder.

    ```bash
    docker compose exec cloudbeaver cp -r /opt/cloudbeaver/workspace/.metadata/qmdb/ /opt/cloudbeaver/workspace/sample/
    ```


3. [Connect](Create-Connection) to the `H2 Embedded V.2` driver:

    - Set the path to `${workspace}/sample/qmdb/qmdb`.

    - Default login and password aren't required unless changed in
      the [Query manager database configuration](Query-manager-database-configuration).

    ![](images/query_manager/query_history/query-history-internal-database.png)

    > The `H2 Embedded V.2` driver might be disabled by default. To enable it,
    see [Server configuration and administration](Server-configuration-administration#disabled-drivers).

4. Open the `QM_QUERY` table to view the Query History.

    ![](images/query_manager/query_history/query-history-data-editor.png)