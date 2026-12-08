<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->

CloudBeaver supports a wide range of databases, including relational, NoSQL, and embedded, providing easy integration
with different systems and business needs.

> **Note**: Not all databases in the list are available for connection by default. If you don't see the database you
> need, contact your server administrator. For instructions on adding new database drivers, refer
> to [the instruction](Drivers-Management).

| Database           | Pre-downloaded driver |
|--------------------|:---------------------:|
| Apache Kyuubi      |           ✓           |
| ClickHouse         |           ✓           |
| Db2 for IBM i      |           ✓           |
| Db2 LUW            |           ✓           |
| DuckDB             |           ✓           |
| Firebird           |           ✓           |
| H2 Embedded        |           ✓           |
| H2 Embedded V.2.1  |           ✓           |
| H2 Embedded V.2.4+ |           ✓           |
| MariaDB            |           ✓           |
| MySQL              |           ✓           |
| Oracle             |           ✓           |
| PostgreSQL         |           ✓           |
| SQL Server         |           ✓           |
| SQLite             |           ✓           |
| Trino              |           ✓           |
| LibSQL             |           ✓           |

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--


| Database                      | Pre-downloaded driver |
|-------------------------------|:---------------------:|
| Altibase                      |           ✓           |
| Apache Arrow                  |                       |
| Apache Calcite Avatica        |                       |
| Apache Doris                  |                       |
| Apache Drill                  |                       |
| Apache Hive 2                 |                       |
| Apache Hive 4+                |                       |
| Apache Ignite                 |                       |
| Apache IoTDB                  |                       |
| Apache Kylin                  |                       |
| Apache Phoenix                |                       |
| Apache Spark                  |                       |
| Athena                        |           ✓           |
| Athena (Legacy)               |                       |
| Aurora DSQL                   |           ✓           |
| Azure Cosmos DB for Cassandra |           ✓           |
| Azure Cosmos DB for MongoDB   |           ✓           |
| Azure Cosmos DB for NoSQL     |           ✓           |
| Azure SQL Server              |           ✓           |
| Babelfish via TDS (beta)      |           ✓           |
| Cache                         |           ✓           |
| Cassandra                     |           ✓           |
| ClickHouse (Legacy)           |                       |
| Cloudberry                    |           ✓           |
| Cloudflare D1                 |                       |
| CloudSQL - MySQL              |                       |
| CloudSQL - PostgreSQL         |           ✓           |
| CloudSQL - SQL Server         |           ✓           |
| CockroachDB                   |           ✓           |
| Couchbase 5+                  |           ✓           |
| CouchDB                       |           ✓           |
| CrateDB                       |           ✓           |
| CrateDB (Legacy)              |                       |
| CSV                           |           ✓           |
| CUBRID                        |           ✓           |
| Dameng                        |           ✓           |
| Databend                      |                       |
| Databricks                    |           ✓           |
| Db2 for z/OS                  |           ✓           |
| Denodo                        |                       |
| DocumentDB                    |           ✓           |
| DolphinDB                     |                       |
| Dremio                        |                       |
| DynamoDB                      |           ✓           |
| EDB                           |           ✓           |
| Elasticsearch                 |           ✓           |
| etcd                          |                       |
| Exasol                        |                       |
| FerretDB                      |           ✓           |
| Files - Multi Format          |           ✓           |
| Firestore                     |           ✓           |
| Fujitsu Enterprise Postgres   |           ✓           |
| GBase 8s                      |                       |
| GaussDB                       |           ✓           |
| Gemfire XD                    |                       |
| GizmoSQL                      |                       |
| Google AlloyDB                |           ✓           |
| Google BigQuery               |           ✓           |
| Google Cloud Bigtable         |           ✓           |
| Google Cloud Spanner          |           ✓           |
| Google Sheets                 |                       |
| Greengage                     |           ✓           |
| Greenplum                     |           ✓           |
| H2 Embedded V.2               |           ✓           |
| H2 Server                     |           ✓           |
| H2GIS Embedded                |                       |
| H2GIS Server                  |                       |
| HANA                          |           ✓           |
| HSQL Server                   |           ✓           |
| InfluxDB                      |           ✓           |
| InfluxDB 2                    |           ✓           |
| InfluxDB 3                    |                       |
| Informix                      |           ✓           |
| Ingres                        |           ✓           |
| InterSystems IRIS             |           ✓           |
| JDBCX                         |                       |
| Jennifer                      |                       |
| JSON                          |           ✓           |
| Kafka (ksqlDB)                |           ✓           |
| Keyspaces                     |           ✓           |
| Kingbase                      |                       |
| Machbase                      |                       |
| Manticore Search              |                       |
| Materialize                   |           ✓           |
| MaxDB                         |           ✓           |
| Microsoft Fabric              |                       |
| Mimer SQL                     |                       |
| MonetDB                       |                       |
| MongoDB                       |           ✓           |
| MySQL 5 (Legacy)              |                       |
| NDB Cluster                   |                       |
| Neo4j                         |                       |
| NetSuite                      |           ✓           |
| Neptune                       |                       |
| Netezza                       |           ✓           |
| NuoDB                         |                       |
| OceanBase                     |                       |
| Ocient                        |                       |
| OmniSci (formerly MapD)       |                       |
| Open Distro Elasticsearch     |                       |
| OpenEdge                      |                       |
| OpenSearch                    |           ✓           |
| Oracle (Legacy)               |           ✓           |
| OrientDB                      |                       |
| Parquet                       |           ✓           |
| PrestoDB                      |                       |
| PrestoSQL                     |                       |
| Raima                         |           ✓           |
| Redshift                      |           ✓           |
| Redis                         |           ✓           |
| RisingWave                    |           ✓           |
| Salesforce                    |           ✓           |
| Salesforce Data 360           |           ✓           |
| Salesforce Data 360 (Legacy)  |                       |
| ScyllaDB                      |           ✓           |
| SingleStore                   |           ✓           |
| SnappyData                    |                       |
| Snowflake                     |           ✓           |
| Solr                          |                       |
| SQL Server (Old driver, jTDS) |                       |
| SQLite Crypt                  |           ✓           |
| SQream DB                     |                       |
| StarRocks                     |                       |
| Sybase jConnect               |           ✓           |
| Sybase jTDS                   |           ✓           |
| TDengine                      |                       |
| TDengine Cloud                |                       |
| Teiid                         |                       |
| Teradata                      |           ✓           |
| TiDB                          |                       |
| TiDB Cloud Lake               |                       |
| TimescaleDB                   |           ✓           |
| Timestream                    |           ✓           |
| TimechoDB                     |           ✓           |
| Timeplus                      |                       |
| Timeplus Proton               |                       |
| Valkey                        |           ✓           |
| VeloDB                        |                       |
| Vertica                       |           ✓           |
| Virtuoso                      |                       |
| XML                           |           ✓           |
| XLSX                          |           ✓           |
| YashanDB                      |                       |
| Yellowbrick                   |           ✓           |
| Yugabyte CQL                  |           ✓           |
| YugabyteDB                    |           ✓           |


-->
<!-- PRO versions: [EE, AWS, GCP] end -->