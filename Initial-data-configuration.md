<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Example configuration](#example-configuration)
- [Configuration properties](#configuration-properties)
<!-- END doctoc -->


### Overview

This document provides guidelines for configuring details about administrator credentials and
predefined [teams](Teams#predefined-team-types) in the CloudBeaver, including their IDs, names, descriptions, and
assigned permissions.

> **Tip:** For more information on server configuration, see [Server Configuration](Server-configuration).

### Example configuration

The path to the initial data configuration file is specified in the `server.database.initialDataConfiguration` section
of the [main server configuration file](Server-configuration#database-configuration).

> **Tip:** By default, the file is located at `/opt/cloudbeaver/conf/initial-data.conf`.

```JSONC
{
    adminName: "cbadmin",
    adminPassword: "cbadmin20",
    teams: [
        {
            subjectId: "admin",
            teamName: "Admin",
            description: "Administrative access. Has total and full authority.",
            permission: ["admin"]
        },
        {
            subjectId: "user",
            teamName: "User",
            description: "Standard user",
            permission: []
        }
    ]
}
```

### Configuration properties

| Name             | Description                                                                                                                        |
|------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `adminName`      | Admin name.                                                                                                                        |
| `adminPassword`  | Admin password.                                                                                                                    |
| `subjectId`      | ID for the team.                                                                                                                   |
| `teamName`       | Name for the team.                                                                                                                 |
| `description`    | Team description.                                                                                                                  |
| `permissions`    | Permissions for the team. Only two roles are available: administrators and other users. To assign admin access, specify `"admin"`. |

> **Note:** By default, admin configurations are not created automatically, but you can create them manually if needed.