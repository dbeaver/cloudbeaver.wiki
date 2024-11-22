<!-- META products: [TE] -->  
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Team Edition features](#team-edition-features)
  - [Web client features](#web-client-features)
  - [Desktop client features](#desktop-client-features)
- [Subscription model](#subscription-model)
- [Supported databases](#supported-databases)
  - [Web database drivers](#web-database-drivers)
  - [Desktop database drivers](#desktop-database-drivers)
    - [Relational databases](#relational-databases)
    - [Non-Relational databases](#non-relational-databases)
<!-- END doctoc -->


### Overview

DBeaver Team Edition is a feature-rich solution, combining the capabilities of CloudBeaver Enterprise and DBeaver
Ultimate products. With both web and desktop clients, it’s built for medium-to-large teams needing collaborative
database management with centralized control and advanced security.

> **Note:** DBeaver Team Edition requires a server deployment.

Team Edition includes:

- **Cross-platform accessibility**: Team Edition includes both web and desktop clients.
- **Collaboration**: Multiple users can share database connections, queries, credentials, SQL scripts, and diagrams.
- **Centralized management**: A Team Edition server enables administrators to manage permissions, monitor activity, and
  audit interactions by controlling shared resources and user roles.
- **User management**: Integration with external user directories, such as Active Directory and Okta, allows seamless
  user provisioning and role-based access control.
- **Flexible deployment**: DBeaver Team Edition can be deployed on the client’s server within a private network for
  secure, on-premises use, or hosted in the cloud. For deployment details,
  see [Team Edition deployment](https://dbeaver.com/docs/cloudbeaver/Team-Edition-deployment/).

### Team Edition features

Many features in Team Edition are shared between the web and desktop clients, such as:

- **Data visualization**:
    - **Data filtering and sorting**: Provides tools to filter and sort data directly within the database
      interface.
    - **Functional panels**: Enhances data manipulation by offering additional space in the Data Editor for managing
      complex data types, accessible via tabs in a dedicated panel.

- **Query development**:
    - **SQL Editor**: Provides code completion for easier writing, auto-formatting, spelling checks, and support for
      variables. Available for both [web client](SQL-Editor)
      and [desktop client](https://dbeaver.com/docs/dbeaver/SQL-Editor/).
    - **AI assistant**: Integrates an AI assistant to offer guidance and automation within the SQL
      Editor. Available for both [web client](AI-Smart-Assistance)
      and [desktop client](https://dbeaver.com/docs/dbeaver/AI-Smart-Assistance)

- **Administrative tasks**:
    - **Entity Relationship Diagrams**: Supports reverse engineering of databases into entity-relationship diagrams.
      Offered in the [web](Entity-Diagrams) and [desktop](https://dbeaver.com/docs/dbeaver/ER-Diagrams/) clients.
    - **Permission and user management**: Manages database permissions and user accounts.
    - **Export and Import from files**: Facilitates data export and import operations, supported in both
      the [web (Data Export)](Data-export) and [web (Data Import)](Data-import), as well as
      the [desktop](https://dbeaver.com/docs/dbeaver/Data-Transfer/) clients.
    - **Database authentication**: Implements database authentication mechanisms to secure access.
    - **Git integration**: Provides version control and change tracking, available across both
       the [web](Team-Edition-Git) and [desktop](https://dbeaver.com/docs/dbeaver/Project-team-work/) clients.

- **Cloud management**:
    - **Cloud Explorer**: Manages and connects to cloud-hosted databases. Available in both [web](Cloud-Explorer)
      and [desktop](https://dbeaver.com/docs/dbeaver/Cloud-Explorer/) clients.
    - **Cloud Storage**: Manages files within cloud environments, supported across [web](Cloud-Storage)
      and [desktop](https://dbeaver.com/docs/dbeaver/Cloud-Storage/) clients.

In addition to shared features, each web and desktop client offers its own unique capabilities:

#### Web client features

![](images/te/web-client-team-edition.png)

The Team Edition web client includes specific capabilities:

- **Setup and configuration**:
    - **Initial setup**: Complete setup of Team Edition available exclusively in the web
      client. [Learn more](Administration#initial-server-configuration)
    - **Server configuration**: Includes identity provider settings for SSO and centralized access management
    - **Domain management**: Allows setting up custom domains or using a provided
      default. [Learn more](Domain-Manager)
    - **Multiple projects**: Supports viewing and organizing multiple projects within the Database
      Navigator. [Learn more](Projects-in-Team-Edition#multiple-projects)

- **User and role management**:
    - **SSO setup**: Enhances security with identity provider configuration for single
      sign-on. [Learn more](Single-Sign-On)
    - **Role-based access**: Controls user access with Editor and Viewer roles. [Learn more](Roles-in-Team-Edition)
    - **User import**: Supports importing users from third-party
      systems. [Learn more](Administration-Users-Provisioning)
    - **Supervisor role**: Enables elevated query privileges within the Query
      Manager. [Learn more](Teams-in-Team-Edition#supervisor)
    - **Session management**: Allows logging users out from active sessions if login limits are exceeded

- **Database and query management**:
    - **Direct server connections**: Simplifies database access with direct server connections
    - **Query history**: Stores a history of past SQL queries, with upcoming support for server-side
      deletion. [Learn more](Query-History)
    - **Database search**: Provides search functionality to locate databases by server address

- **Data and file handling**:
    - **Collaborative dataset editing**: Enables team-based data modifications directly within the web
      client. [Learn more](Datasets-in-Team-Edition)
    - **Cloud file editing**: Allows users to edit files stored in Cloud Storage. [Learn more](Cloud-Storage)

#### Desktop client features

![](images/te/desktop-client-team-edition.png)

The Team Edition desktop client offers several unique capabilities:

- **Data visualization**:
    - **Color coding and highlighting**: Simplifies data analysis by color-coding and highlighting table rows and fields
      based on conditions. [Learn more](https://dbeaver.com/docs/dbeaver/SQL-Code-Editor/)
    - **Tableau integration**: Facilitates integration with Tableau for advanced data visualization and
      analysis. [Learn more](https://dbeaver.com/docs/dbeaver/Tableau-integration-in-DBeaver/)

- **Query development**:
    - **Execution plan visualization**: Provides detailed visualizations of SQL execution
      plans. [Learn more](https://dbeaver.com/docs/dbeaver/Query-Execution-Plan/)
    - **Visual Query Builder (VQB)**: Provides a graphical interface to construct SQL queries without writing
      code. [Learn more](https://dbeaver.com/docs/dbeaver/Visual-Query-Builder/)
    - **SQL debugger**: Offers an SQL debugger specifically designed for PostgreSQL, aiding in query development and
      troubleshooting. [Learn more](https://dbeaver.com/docs/dbeaver/PGDebugger/)
    - **AI Chat**: Integrates an AI-driven chat assistant to provide real-time query support within the SQL
      editor. [Learn more](https://dbeaver.com/docs/dbeaver/AI-Smart-Assistance/)

- **Administrative tasks**:
    - **Metadata editor**: Enables the management and editing of database metadata
    - **Edit mode for ER-Diagrams**: Offers functionalities for editing entity-relationship diagrams to aid in database
      design. [Learn more](https://dbeaver.com/docs/dbeaver/Edit-mode/)
    - **Administrative tools**:
        - **Backup and Restore**: Ensures data safety by offering functionalities for backing up and restoring
          databases. [Learn more](https://dbeaver.com/docs/dbeaver/Backup-Restore/)
        - **Analyze and vacuum**: Optimizes database performance by analyzing and vacuuming database objects
    - **Permission and user management**: Manages database permissions and user accounts
    - **Schema comparison**: Provides tools for comparing database schemas within the same or across different
      databases. [Learn more](https://dbeaver.com/docs/dbeaver/Data-compare/)
    - **Data comparison**: Offers tools for comparing data within or across different
      databases. [Learn more](https://dbeaver.com/docs/dbeaver/Schema-compare/)
    - **Mock data generator**: Provides tools for generating mock data, useful for testing and
      development. [Learn more](https://dbeaver.com/docs/dbeaver/Mock-Data-Generation-in-DBeaver/)

- **Data migration**:
    - **Direct transfer between databases**: Allows efficient data migration between different databases or
      systems. [Learn more](https://dbeaver.com/docs/dbeaver/Data-migration/)

- **Automation**:
    - **Task manager**: A tool for managing and monitoring database tasks, enhancing productivity and
      organization. [Learn more](https://dbeaver.com/docs/dbeaver/Task-Management/)
    - **Task scheduler**: Allows scheduling of database tasks, automating routine
      operations. [Learn more](https://dbeaver.com/docs/dbeaver/Task-Scheduler/)

- **Kafka support**: Provides integration with Apache Kafka

### Subscription model

The Team Edition is offered as an annual subscription, which must be renewed to continue receiving updates and support.

[Discover more about the DBeaver Team Edition and subscribe](https://dbeaver.com/dbeaver-team-edition/)

### Supported databases

#### Web database drivers

The Team Edition web client supports a wide range of databases. For a full list, refer
to [Supported databases](Supported-databases)

#### Desktop database drivers

The Team Edition desktop client has a comprehensive set of JDBC drivers, offering connectivity to various databases
without needing separate downloads and configurations. Additionally, a versatile ODBC driver is supported for broader
database compatibility.

> For additional details on utilizing the ODBC driver, please consult
> the [ODBC-JDBC driver](https://dbeaver.com/docs/dbeaver/ODBC-JDBC-Driver/) article.

##### Relational databases

| Database name                                                                                                       | Available through Cloud Explorer |
|---------------------------------------------------------------------------------------------------------------------|:--------------------------------:|
| **Altibase**                                                                                                        |                -                 |
| **Apache Arrow**                                                                                                    |                -                 |
| **Apache Calcite Avatica**                                                                                          |                -                 |
| **Apache Kylin**                                                                                                    |                -                 |
| **Azure Databricks**                                                                                                |                -                 |
| **Azure SQL Server**                                                                                                |                ✓                 |
| **Babelfish via TDS (beta)**                                                                                        |                -                 |
| **CUBRID**                                                                                                          |                -                 |
| **Cache**                                                                                                           |                -                 |
| [**ClickHouse**](https://dbeaver.com/docs/dbeaver/Clickhouse/)                                                      |                -                 |
| [**ClickHouse (Legacy)**](https://dbeaver.com/docs/dbeaver/Clickhouse/)                                             |                -                 |
| [**CloudSQL - MySQL**](https://dbeaver.com/docs/dbeaver/Database-driver-MySQL-on-Google-Cloud/)                     |                ✓                 |
| [**CloudSQL - PostgreSQL**](https://dbeaver.com/docs/dbeaver/Database-driver-PostgreSQL-on-Google-Cloud/)           |                ✓                 |
| [**CloudSQL - SQL Server**](https://dbeaver.com/docs/dbeaver/Database-driver-Microsoft-SQL-Server-on-Google-Cloud/) |                ✓                 |
| **CockroachDB**                                                                                                     |                -                 |
| **CrateDB**                                                                                                         |                -                 |
| **CrateDB (Legacy)**                                                                                                |                -                 |
| **Dameng**                                                                                                          |                -                 |
| **Data Virtuality**                                                                                                 |                -                 |
| [**Db2 for IBM i**](https://dbeaver.com/docs/dbeaver/Database-driver-IBM-Db2/)                                      |                -                 |
| [**Db2 for LUW**](https://dbeaver.com/docs/dbeaver/Database-driver-IBM-Db2/)                                        |                -                 |
| [**Db2 for z/OS**](https://dbeaver.com/docs/dbeaver/Database-driver-IBM-Db2/)                                       |                -                 |
| **Denodo 8**                                                                                                        |                -                 |
| **Derby Embedded**                                                                                                  |                -                 |
| **Derby Server**                                                                                                    |                -                 |
| **Dremio**                                                                                                          |                -                 |
| **DuckDB**                                                                                                          |                -                 |
| **EDB**                                                                                                             |                -                 |
| **Exasol**                                                                                                          |                -                 |
| **Firebird**                                                                                                        |                -                 |
| **Fujitsu Enterprise Postgres**                                                                                     |                -                 |
| **GaussDB**                                                                                                         |                -                 |
| [**Google AlloyDB**](https://dbeaver.com/docs/dbeaver/Database-driver-AlloyDB-for-PostgreSQL/)                      |                ✓                 |
| **Google Cloud Spanner**                                                                                            |                ✓                 |
| [**Greenplum**](https://dbeaver.com/docs/dbeaver/Database-driver-Greenplum/)                                        |                -                 |
| **H2 Embedded**                                                                                                     |                -                 |
| **H2 Embedded V.2**                                                                                                 |                -                 |
| **H2 Server**                                                                                                       |                -                 |
| **H2GIS Embedded**                                                                                                  |                -                 |
| **H2GIS Server**                                                                                                    |                -                 |
| **HANA**                                                                                                            |                -                 |
| **HSQL Embedded**                                                                                                   |                -                 |
| **HSQL Server**                                                                                                     |                -                 |
| **Informix**                                                                                                        |                -                 |
| **Ingres**                                                                                                          |                -                 |
| **InterSystems IRIS**                                                                                               |                -                 |
| **JDBCX**                                                                                                           |                -                 |
| **Jennifer**                                                                                                        |                -                 |
| **Kognitio**                                                                                                        |                -                 |
| **MS Access (UCanAccess)**                                                                                          |                -                 |
| [**MariaDB**](https://dbeaver.com/docs/dbeaver/Database-driver-MariaDB/)                                            |                -                 |
| **Materialize**                                                                                                     |                -                 |
| **MaxDB**                                                                                                           |                -                 |
| **Mimer SQL**                                                                                                       |                -                 |
| **MonetDB**                                                                                                         |                -                 |
| [**MySQL**](https://dbeaver.com/docs/dbeaver/Database-driver-MySQL/)                                                |                ✓                 |
| [**MySQL 5 (Legacy)**](https://dbeaver.com/docs/dbeaver/Database-driver-MySQL/)                                     |                -                 |
| **NDB Cluster**                                                                                                     |                -                 |
| **NetSuite**                                                                                                        |                -                 |
| [**Netezza**](https://dbeaver.com/docs/dbeaver/Database-driver-Netezza/)                                            |                -                 |
| **NuoDB**                                                                                                           |                -                 |
| [**ODBC**](https://dbeaver.com/docs/dbeaver/ODBC-JDBC-Driver/)                                                      |                -                 |
| **OceanBase**                                                                                                       |                -                 |
| **Ocient**                                                                                                          |                -                 |
| **OmniSci (formerly MapD)**                                                                                         |                -                 |
| **OpenEdge**                                                                                                        |                -                 |
| **OpenSearch**                                                                                                      |                -                 |
| [**Oracle**](https://dbeaver.com/docs/dbeaver/Oracle/)                                                              |                ✓                 |
| **Pervasive SQL**                                                                                                   |                -                 |
| [**PostgreSQL**](https://dbeaver.com/docs/dbeaver/Database-driver-PostgreSQL/)                                      |                ✓                 |
| **PrestoDB**                                                                                                        |                -                 |
| **PrestoSQL**                                                                                                       |                -                 |
| **Raima**                                                                                                           |                -                 |
| [**Redshift**](https://dbeaver.com/docs/dbeaver/Database-driver-Amazon-Redshift/)                                   |                ✓                 |
| **RisingWave**                                                                                                      |                -                 |
| **SAP ASE jConnect**                                                                                                |                -                 |
| [**SQL Server**](https://dbeaver.com/docs/dbeaver/Database-driver-Microsoft-SQL-Server/)                            |                ✓                 |
| [**SQL Server (Old driver, jTDS)**](https://dbeaver.com/docs/dbeaver/Database-driver-Microsoft-SQL-Server/)         |                -                 |
| [**SQLite**](https://dbeaver.com/docs/dbeaver/Database-driver-SQLite/)                                              |                -                 |
| [**SQLite Crypt**](https://dbeaver.com/docs/dbeaver/Database-driver-SQLite/)                                        |                -                 |
| **SQream DB**                                                                                                       |                -                 |
| [**Salesforce**](https://dbeaver.com/docs/dbeaver/Database-driver-Salesforce/)                                      |                -                 |
| **Salesforce Data Cloud**                                                                                           |                -                 |
| **SingleStore**                                                                                                     |                -                 |
| [**Snowflake**](https://dbeaver.com/docs/dbeaver/Snowflake/)                                                        |                -                 |
| **StarRocks**                                                                                                       |                -                 |
| **Sybase jConnect**                                                                                                 |                -                 |
| **Sybase jTDS**                                                                                                     |                -                 |
| [**Teradata**](https://dbeaver.com/docs/dbeaver/Database-driver-Teradata/)                                          |                -                 |
| **TiDB**                                                                                                            |                -                 |
| **Trino**                                                                                                           |                -                 |
| **Vertica**                                                                                                         |                -                 |
| **Virtuoso**                                                                                                        |                -                 |
| **Yellowbrick**                                                                                                     |                -                 |
| **YugabyteDB**                                                                                                      |                -                 |

##### Non-Relational databases

| Database name                                                                         | Available through Cloud Explorer |
|---------------------------------------------------------------------------------------|:--------------------------------:|
| **Apache Drill**                                                                      |                -                 |
| [**Apache Hive**](https://dbeaver.com/docs/dbeaver/Apache-Hive/)                      |                -                 |
| **Apache Ignite**                                                                     |                -                 |
| **Apache Kyuubi**                                                                     |                -                 |
| **Apache Phoenix**                                                                    |                -                 |
| **Apache Spark**                                                                      |                -                 |
| [**Athena**](https://dbeaver.com/docs/dbeaver/Database-driver-Amazon-Athena/)         |                ✓                 |
| **CSV**                                                                               |                -                 |
| [**Cassandra**](https://dbeaver.com/docs/dbeaver/Cassandra/)                          |                -                 |
| **Cloudera Impala**                                                                   |                -                 |
| **CosmosDB (Cassandra)**                                                              |                ✓                 |
| [**CosmosDB (MongoDB)**](https://dbeaver.com/docs/dbeaver/Database-driver-CosmosDB/)  |                ✓                 |
| **CouchDB**                                                                           |                -                 |
| [**Couchbase**](https://dbeaver.com/docs/dbeaver/Couchbase/)                          |                -                 |
| [**Couchbase 5+**](https://dbeaver.com/docs/dbeaver/Couchbase/)                       |                -                 |
| **DBF**                                                                               |                -                 |
| [**DocumentDB**](https://dbeaver.com/docs/dbeaver/AWS-DocumentDB/)                    |                ✓                 |
| [**DynamoDB**](https://dbeaver.com/docs/dbeaver/AWS-DynamoDB/)                        |                ✓                 |
| **Elasticsearch**                                                                     |                -                 |
| [**Firestore**](https://dbeaver.com/docs/dbeaver/Database-driver-Firestore/)          |                ✓                 |
| **Gemfire XD**                                                                        |                -                 |
| [**Google BigQuery**](https://dbeaver.com/docs/dbeaver/Database-driver-BigQuery/)     |                ✓                 |
| [**Google Cloud Bigtable**](https://dbeaver.com/docs/dbeaver/Google-Bigtable/)        |                ✓                 |
| [**InfluxDB**](https://dbeaver.com/docs/dbeaver/InfluxDB/)                            |                -                 |
| [**InfluxDB 2**](https://dbeaver.com/docs/dbeaver/InfluxDB/)                          |                -                 |
| [**InfluxDB 3**](https://dbeaver.com/docs/dbeaver/InfluxDB/)                          |                -                 |
| **Kafka (ksqlDB)**                                                                    |                -                 |
| [**Keyspaces**](https://dbeaver.com/docs/dbeaver/AWS-Keyspaces/)                      |                ✓                 |
| **Machbase**                                                                          |                -                 |
| [**MongoDB**](https://dbeaver.com/docs/dbeaver/MongoDB/)                              |                -                 |
| **Neo4j**                                                                             |                -                 |
| **Neptune**                                                                           |                ✓                 |
| **Open Distro Elasticsearch**                                                         |                -                 |
| **OrientDB**                                                                          |                -                 |
| [**Redis**](https://dbeaver.com/docs/dbeaver/Redis/)                                  |                -                 |
| **ScyllaDB**                                                                          |                -                 |
| **SnappyData**                                                                        |                -                 |
| **Solr**                                                                              |                -                 |
| **TDengine**                                                                          |                -                 |
| **TDengine Cloud**                                                                    |                -                 |
| **TimescaleDB**                                                                       |                -                 |
| [**Timestream**](https://dbeaver.com/docs/dbeaver/Database-driver-Amazon-Timestream/) |                ✓                 |
| **Yugabyte CQL**                                                                      |                -                 |