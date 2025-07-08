<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Deploy CloudBeaver](#deploy-cloudbeaver)
- [Create a new connection](#create-a-new-connection)
- [Resources for database operations](#resources-for-database-operations)
- [Additional resources](#additional-resources)
<!-- END doctoc -->


This guide helps you quickly deploy CloudBeaver. You’ll launch the server, open the app in your browser, and
prepare it for database connections.

### Deploy CloudBeaver

The easiest way to run CloudBeaver is with Docker Compose:

   > **Tip**: You can also deploy CloudBeaver on Kubernetes, or in the cloud.
   > See [CloudBeaver deployment](CloudBeaver-Deployment) for more options.

1. Clone the [deployment repo](https://github.com/dbeaver/cloudbeaver-deploy) and navigate to the repository:

    ```
    git clone https://github.com/dbeaver/cloudbeaver-deploy
    cd ~/cloudbeaver-deploy
    ```

2. Copy the example file to create your `.env` file:

    ```bash
    cp .env.example .env
    ```

    Then open the file and make sure to change the default database password:

    ```bash
    nano .env
    ```

     > **Tip**: This file controls startup settings like ports, database config, and proxy type.
     > See [environment file variables](CloudBeaver-Enterprise-deployment-from-docker-compose#environment-file-configuration) and [server configuration](Server-configuration).

3. Start the server:

    ```
    docker-compose up -d
    ```

4. Open `http://<server-ip>:8978` in your browser to launch the easy config wizard.

    1. Follow the steps in the [easy config wizard](Administration).

    2. If you’re using a paid version, you’ll need to provide your license key. [Learn more](License-Management)

    > **Need custom networking, HTTPS, or a proxy?**
    > See [Proxy configuration](Proxy-Configuration) and [Domain Manager](Domain-Manager).

5. Once setup is complete, continue with **[Basic operations](Basic-operations)**.

> **Using the Community Edition?**: See the [CloudBeaver Community deployment instructions](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-from-docker-image) in the GitHub wiki.

### Create a new connection

1. Click the `+` button in the top menu and select **New Connection**.
2. Choose a driver.
3. Fill in connection details.

    > See [configuring connection settings](Create-Connection#configuring-connection-settings) for help.

4. Click **Test** to check the connection (optional).
5. Click **Create**.

### Resources for database operations

- **[Interface overview](CloudBeaver-overview)** <br>Overview of CloudBeaver's web interface.

- **[Database Navigator](Database-Navigator)** <br>Navigation through database schemas and objects.

- **[Database objects](Database-Object-Editor)** <br>Managing database objects.

- **[Data Editor](Data-editor)** <br>Data management and editing.

- **[Run queries](SQL-Editor)** <br>Running SQL queries and scripts.

- **[Database diagrams](Entity-Diagrams)** <br>Database structure visualization.

- **[Export data](Data-export)** <br>Export tables, query results in different formats.

- **[Import data](Data-import)** <br>Import data into databases from files in different formats.

- **[Use AI](AI-Smart-Assistance)** <br>AI features for database tasks.

### Additional resources

- **[DBeaver Blog](https://dbeaver.com/blog/)** <br>News and updates from the CloudBeaver team.

- **[Twitter updates](https://twitter.com/dbeaver_news)** <br>News and updates on Twitter.

- **[Edition comparison](https://dbeaver.com/edition/)** <br>Comparison of DBeaver editions.