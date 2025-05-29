<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Automated migration from H2 to PostgreSQL](#automated-migration-from-h2-to-postgresql)
  - [Migration conditions](#migration-conditions)
  - [Environment configuration](#environment-configuration)
  - [During migration](#during-migration)
  - [Post-migration](#post-migration)
<!-- END doctoc -->

### Overview

By default, the H2 database is used as the internal database for the Community, Enterprise, and AWS Editions of
CloudBeaver. The Team Edition employs PostgreSQL.

Starting with version `24.2.0`, PostgreSQL becomes the default database in the Docker Compose configurations we provide
for the Enterprise and AWS Editions. The Community Edition continues to use the H2 database.

If you have previously used the H2 database and are transitioning to new Docker Compose setup, an automatic
migration to PostgreSQL will be triggered. This migration is designed to seamlessly transfer all server data from H2 to
PostgreSQL with minimal intervention required.

> **Warning:** Update only the database login and password. Any other changes will break the migration.

### Automated migration from H2 to PostgreSQL

To ensure the automated migration from H2 to PostgreSQL occurs, you need to use the version `24.2.0` or later. This
migration is necessary for older installations. If it's a new deployment, migration is not required because there is
no old data and PostgreSQL will be used immediately.

> For deployment details, refer to the repository: [CloudBeaver deploy](https://github.com/dbeaver/cloudbeaver-deploy).

#### Migration conditions

For the migration to be initiated, the following conditions must be met:

- CloudBeaver must be set to use the standard H2 configuration.
    - `${workspace}/.data/cb.h2v2.dat` should be a valid standard database.
    - `${workspace}/.data/my_db_name.h2v2.dat` is a custom H2 database which will not trigger migration as it indicates
      manual customization by the administrator.
    - `${workspace}/.data111111/cb.h2v2.dat` is also considered a custom database.

#### Environment configuration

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
- `CLOUDBEAVER_DB_PASSWORD=StR0NgP2s`

#### During migration

- The application will not be accessible, and an error message will be displayed across the screen to prevent any
  operations that might disrupt the process.
- Migration includes the internal database with user lists and access rights and the Query Manager (QM) with the
  history of executed queries.
- If the QM has a substantial amount of data, the migration might take an extended period, during which it is advised
  not to turn off the server.

#### Post-migration

- Once migration is successful, the old databases are backed up and are not directly accessible; they will be stored
  with new names in their original locations.
- Reverting to the old configuration is possible only through manual intervention.