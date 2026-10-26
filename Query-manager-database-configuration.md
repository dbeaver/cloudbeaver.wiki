<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Example configuration](#example-configuration)
- [Configuration properties](#configuration-properties)
<!-- END doctoc -->


This document provides guidelines for configuring the Query Manager database in CloudBeaver using the server configuration file.

> For more information on Query Manager, see [Query Manager](Query-Manager).
> For more details on configuration, see the [CloudBeaver server configuration](Server-configuration).

</br>
> **Note**: If the Query Manager database is configured using environment variables during application deployment, these settings may not be visible in the configuration file.

## Example configuration

The Query Manager database configuration is located under the `qm` section of
the main server configuration file.

```JSONC
{
    server: {
        productSettings: {
            "qmdb.fileRotation.enabled": "${CLOUDBEAVER_QMDB_FILE_ROTATION_ENABLED:false}",
            "qmdb.fileRotation.maxSizeBytes": "${CLOUDBEAVER_QMDB_FILE_ROTATION_MAX_SIZE_BYTES:10000000}",
            "qmdb.fileRotation.periodHours": "${CLOUDBEAVER_QMDB_FILE_ROTATION_PERIOD_HOURS:24}"
        }
    },
    qm: {
        driver: "${CLOUDBEAVER_QM_DB_DRIVER:postgres-jdbc}",
        url: "${CLOUDBEAVER_QM_DB_URL:jdbc:postgresql://postgres:5432/cloudbeaver}",
        user: "${CLOUDBEAVER_QM_DB_USER:''}",
        password: "${CLOUDBEAVER_QM_DB_PASSWORD:''}",
        schema: "${CLOUDBEAVER_QM_DB_SCHEMA:''}",
        pool: {
            minIdleConnections: "${CLOUDBEAVER_QM_DB_MIN_IDLE_CONNECTIONS:4}",
            maxIdleConnections: "${CLOUDBEAVER_QM_DB_MAX_IDLE_CONNECTIONS:10}",
            maxConnections: "${CLOUDBEAVER_QM_DB_MAX_CONNECTIONS:100}",
            validationQuery: "${CLOUDBEAVER_QM_DB_VALIDATION_QUERY:SELECT 1}"
        },
        backupEnabled: "${CLOUDBEAVER_QM_DB_BACKUP_ENABLED:true}"
    }
}
```

## Configuration properties

| Name                             | Environment variable                                              | Default value                                 | Units       | Description                                                                                                                                                                                                                                                                            |
|----------------------------------|-------------------------------------------------------------------|-----------------------------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `driver`                         | `CLOUDBEAVER_QM_DB_DRIVER`                                        | `postgres-jdbc`                               | string      | Database driver ID for the Query Manager database:</br>- PostgreSQL (recommended) ![](images/commercial.png 'Available only in PRO') - `postgres-jdbc`</br>- MariaDB ![](images/commercial.png 'Available only in PRO') - `mariaDB`</br>- Oracle ![](images/commercial.png 'Available only in PRO') - `oracle_thin`</br>- SQL Server ![](images/commercial.png 'Available only in PRO') - `mssql`</br>- H2 - `h2_embedded` |
| `url`                            | `CLOUDBEAVER_QM_DB_URL`                                           | `jdbc:postgresql://postgres:5432/cloudbeaver` | string      | Database JDBC URL (e.g., `jdbc:postgresql://localhost:5432/qm`).                                                                                                                                                                                                                       |
| `user`                           | `CLOUDBEAVER_QM_DB_USER`                                          | `''`                                          | string      | Database user name.                                                                                                                                                                                                                                                                    |
| `password`                       | `CLOUDBEAVER_QM_DB_PASSWORD`                                      | `''`                                          | string      | Database user password.                                                                                                                                                                                                                                                                |
| `schema`                         | `CLOUDBEAVER_QM_DB_SCHEMA`                                        | `''`                                          | string      | Database schema.                                                                                                                                                                                                                                                                       |
| `minIdleConnections`             | `CLOUDBEAVER_QM_DB_MIN_IDLE_CONNECTIONS`                          | `4`                                           | number      | Minimum idle connections for the connection pool.                                                                                                                                                                                                                                      |
| `maxIdleConnections`             | `CLOUDBEAVER_QM_DB_MAX_IDLE_CONNECTIONS`                          | `10`                                          | number      | Maximum idle connections for the connection pool.                                                                                                                                                                                                                                      |
| `maxConnections`                 | `CLOUDBEAVER_QM_DB_MAX_CONNECTIONS`                               | `100`                                         | number      | Maximum total connections in the pool.                                                                                                                                                                                                                                                 |
| `validationQuery`                | `CLOUDBEAVER_QM_DB_VALIDATION_QUERY`                              | `SELECT 1`                                    | string      | Query to validate connections.                                                                                                                                                                                                                                                         |
| `backupEnabled`                  | `CLOUDBEAVER_QM_DB_BACKUP_ENABLED`                                | `true`                                        | boolean     | Enables or disables backup of the Query Manager database.                                                                                                                                                                                                                              |
| -                                | `CLOUDBEAVER_QM_SAVE_TO_FILE_FOLDER` ![](images/commercial.png 'Available only in PRO')            | -                                             | folder path | Folder used by query manager file storage; absolute paths are used directly, relative paths resolve under servlet application home, and an unset value uses the workspace metadata folder.                                                                                             |
| `qmdb.fileRotation.enabled`      | `CLOUDBEAVER_QMDB_FILE_ROTATION_ENABLED` ![](images/commercial.png 'Available only in PRO')        | `false`                                       | boolean     | Enables query manager file rotation.                                                                                                                                                                                                                                                   |
| `qmdb.fileRotation.maxSizeBytes` | `CLOUDBEAVER_QMDB_FILE_ROTATION_MAX_SIZE_BYTES` ![](images/commercial.png 'Available only in PRO') | `10000000`                                    | bytes       | Maximum file size that triggers rotation when file rotation is enabled; alternative to the time threshold.                                                                                                                                                                             |
| `qmdb.fileRotation.periodHours`  | `CLOUDBEAVER_QMDB_FILE_ROTATION_PERIOD_HOURS` ![](images/commercial.png 'Available only in PRO')   | `24`                                          | hours       | Number of hours that triggers rotation when file rotation is enabled; alternative to the size threshold.                                                                                                                                                                               |