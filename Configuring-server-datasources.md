<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Datasources configuration file](#datasources-configuration-file)
  - [Pre-configuring credentials](#pre-configuring-credentials)
    - [SSH tunnel credentials](#ssh-tunnel-credentials)
- [Managing access to connections](#managing-access-to-connections)
<!-- END doctoc -->


As an administrator, you can pre-configure database connections for your CloudBeaver server. Users just pick a
connection from the toolbar and enter their credentials - no other setup needed on their side.

## Datasources configuration file

Connections are defined in `data-sources.json`, located in `${WORKSPACE}/workspace/GlobalConfiguration/.dbeaver`.

> **Tip**: To find your workspace, see [Workspace location](Workspace-Location).

### Pre-configuring credentials

If you deploy the server repeatedly, you can include credentials directly in `data-sources.json` instead of setting them
up in the UI each time.

> **Warning**: Credentials in `data-sources.json` are stored in plain text until the first connection. Make sure no
> unauthorized users have access to the server config files during this time.

To pre-configure credentials:

1. Add `auth-properties` with your credentials to `data-sources.json`. The `auth-properties` field names depend on the
   auth model.
2. Start the server.
3. Open the connection in the UI for the first time.
4. CloudBeaver encrypts the credentials, removes them from `data-sources.json`, and users can connect from now on
   without entering credentials.

> **Example**:
>
> ```json
> {
>   "folders": {},
>   "connections": {
>     "postgres-jdbc-test": {
>       "provider": "postgresql",
>       "driver": "postgres-jdbc",
>       "name": "PostgreSQL_test",
>       "configuration": {
>         "host": "localhost",
>         "port": "5432",
>         "database": "postgres",
>         "url": "jdbc:postgresql://localhost:5432/postgres",
>         "configurationType": "MANUAL",
>         "type": "dev",
>         "closeIdleConnection": true,
>         "auth-model": "native",
>         "auth-properties": {
>           "name": "postgres",
>           "password": "postgres"
>         },
>         "bootstrap": {
>           "autocommit": true
>         }
>       }
>     }
>   }
> }
> ```
>
> This file follows the same format as
> the [DBeaver](https://dbeaver.com/docs/dbeaver/Configuration-files-in-DBeaver/#other-configuration-files) datasources
> configuration file. You can create this configuration in DBeaver and then copy it to your CloudBeaver server.

#### SSH tunnel credentials

To pre-configure SSH tunnel credentials, add them to the `handlers.ssh_tunnel` block inside the connection configuration.

> **Example**:
>
> ```json
> "handlers": {
>   "ssh_tunnel": {
>     "type": "TUNNEL",
>     "enabled": true,
>     "save-password": true,
>     "properties": {
>       "host": "your-ssh-host",
>       "port": 22,
>       "authType": "PASSWORD",
>       "keyValue": "your-ssh-key",
>       "user": "your-ssh-username"
>     }
>   }
> }
> ```

## Managing access to connections

You can control which users and teams have access to each pre-configured connection. For details,
see [Pre-configured permissions for connections](Pre-configured-permissions-for-connections).