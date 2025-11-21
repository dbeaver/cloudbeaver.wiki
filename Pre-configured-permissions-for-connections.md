<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Example configuration](#example-configuration)
<!-- END doctoc -->


You can control access to [pre-configured connections](Configuring-server-datasources) for specific users and teams
using a permissions configuration file.

The configuration is located in ${WORKSPACE}/workspace/GlobalConfiguration/.dbeaver/data-sources-permissions.json` (
see [Workspace location](Workspace-Location) for details).

> **Important**: The permissions configuration is applied on the first server start and on each restart.  
> Make sure the required [users](Users) and [teams](Teams) already exist before assigning permissions.  
> For details on creating predefined teams, see [Initial data configuration](Initial-data-configuration).

## Example configuration

```js
{
    "test-mysql-1234567890": ["test_team"],
    "test-postgresql-1234567890": ["test_team", "test_user"]
}
```

- `"test-mysql-1234567890"` and `"test-postgresql-1234567890"` - connection IDs. You can get them from the [connection configuration file](Create-Connection).  
- `["test_team", "test_user"]` - list of users and teams who will have access to the connection.