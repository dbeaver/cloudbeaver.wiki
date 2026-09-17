<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [Accessing the internal database](#accessing-the-internal-database)
  - [Connect to the database](#connect-to-the-database)
- [Changing the database password](#changing-the-database-password)
- [Automated migration from H2 to PostgreSQL](#automated-migration-from-h2-to-postgresql)
  - [Migration conditions](#migration-conditions)
  - [Environment configuration](#environment-configuration)
  - [During migration](#during-migration)
  - [Post-migration](#post-migration)
<!-- END doctoc -->


This article describes supported database engines, how to access the internal database in different deployment types,
and how to perform common operational tasks such as password changes and migration.

CloudBeaver stores core system data, including users, access control data, and query history.

## Supported databases

CloudBeaver supports the following database engines:

- PostgreSQL (default) ![](images/commercial.png 'Available only in PRO')
- MariaDB ![](images/commercial.png 'Available only in PRO')
- Oracle ![](images/commercial.png 'Available only in PRO')
- SQL Server ![](images/commercial.png 'Available only in PRO')
- H2

> Starting with version `24.2.0`, PostgreSQL becomes the default database in the Docker Compose configurations we provide
> for the Enterprise and AWS Editions. The Community Edition continues to use the H2 database.
> 
> If you have previously used the H2 database and are transitioning to new Docker Compose setup, an [automatic
> migration](#automated-migration-from-h2-to-postgresql) to PostgreSQL will be triggered.

## Accessing the internal database

To access internal database data for administrative or diagnostic purposes, you may need temporary direct access to the
database service.

### Connect to the database

1. Identify database connection parameters used by the server

    > **Tip**: Look for `CLOUDBEAVER_DB_*` in the `.env` file or `backend.cloudbeaver_db_*`in `k8s/values.yaml`.

2. [Create a connection](Create-Connection)

    > **Example**: Typical PostgreSQL connection settings.
    >
    > - Host: `postgres`
    > - Port: default is `5432`
    > - Database: default is `cloudbeaver`
    > - User: value of `CLOUDBEAVER_DB_USER`
    > - Password: value of `CLOUDBEAVER_DB_PASSWORD`
    > 
    > Default credentials depend on your deployment configuration and may differ from standard PostgreSQL defaults.
    > 
    > ![](images/query_manager/query_history/query-history-internal-database.png)

3. Open the `cloudbeaver` database.

## Changing the database password
1. Change passwords value:

    - for compose `.env` value of `CLOUDBEAVER_DB_PASSWORD` variable
    - for k8s in `k8s/values.yaml` value of `backend.cloudbeaver_db_password` variable
    
    > **Example**: `CLOUDBEAVER_DB_PASSWORD=**********`.

2. Login into postgres container:

    - for compose from deployment dir run `docker compose exec -it postgres psql -U postgres`
    - for k8s with kubectl run `kubectl exec -it postgres-*********-***** -- psql -U postgres`

3. Change postgres password:

    - `ALTER USER postgres WITH PASSWORD '**********';`

4. Restart or redeploy cluster services:

    - for compose in deployment dir execute `docker compose up -d` command
    - for k8s in deployment dir execute `helm upgrade cloudbeaver ./k8s`

## Automated migration from H2 to PostgreSQL

> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.

> **Warning:** Update only the database login and password. Any other changes will break the migration.

To ensure the automated migration from H2 to PostgreSQL occurs, you need to use the version `24.2.0` or later. This
migration is necessary for older installations. If it's a new deployment, migration is not required because there is
no old data and PostgreSQL will be used immediately.

> For deployment details, refer to the [CloudBeaver deploy repository](https://github.com/dbeaver/cloudbeaver-deploy).

### Migration conditions

For the migration to be initiated, the following conditions must be met:

- CloudBeaver must be set to use the standard H2 configuration.
    - `${workspace}/.data/cb.h2v2.dat` should be a valid standard database.
    - `${workspace}/.data/my_db_name.h2v2.dat` is a custom H2 database which will not trigger migration as it indicates
      manual customization by the administrator.
    - `${workspace}/.data111111/cb.h2v2.dat` is also considered a custom database.

### Environment configuration

Standard environment values for database connection must be in place:

- **Driver**: `CLOUDBEAVER_DB_DRIVER=postgres-jdbc`
- **URL**: `CLOUDBEAVER_DB_URL=jdbc:postgresql://postgres:5432/cloudbeaver` (changes to the host or database name
  prevent migration).
- **Schema**: `CLOUDBEAVER_DB_SCHEMA=cb` (must not be changed).

The following Query Manager (QM) environment settings should match:

- `CLOUDBEAVER_QM_DB_DRIVER=${CLOUDBEAVER_DB_DRIVER}`
- `CLOUDBEAVER_QM_DB_URL=${CLOUDBEAVER_DB_URL}`
- `CLOUDBEAVER_QM_DB_SCHEMA=qm`

However, it is advisable to change the PostgreSQL username and password for security reasons:

- `CLOUDBEAVER_DB_USER=postgres`
- `CLOUDBEAVER_DB_PASSWORD=**********`

### During migration

- The application will not be accessible, and an error message will be displayed across the screen to prevent any
  operations that might disrupt the process.
- Migration includes the internal database with user lists and access rights and the Query Manager (QM) with the
  history of executed queries.
- If the QM has a substantial amount of data, the migration might take an extended period, during which it is advised
  not to turn off the server.

### Post-migration

- Once migration is successful, the old databases are backed up and are not directly accessible; they will be stored
  with new names in their original locations.
- Reverting to the old configuration is possible only through manual intervention.

<!-- PRO versions: [CE] start -->
> **Note**: The Community Edition image doesn't include PostgreSQL client tools (`pg_dump`). If you configure PostgreSQL as the
> management database, automatic pre-migration backup will fail and the container won't start. Set
`CLOUDBEAVER_DB_BACKUP_ENABLED=false` and back up the database manually before upgrading.
> See [Workspace backup](CloudBeaver-Workspace-Backup#automatic-postgresql-backup-fails-during-upgrade) for details.
<!-- PRO versions: [CE] end -->