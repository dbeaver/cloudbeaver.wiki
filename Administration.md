<!-- frontmatter client=Web description="Set up administration features in CloudBeaver: Create an admin account, configure server settings, and learn CloudBeaver login procedures." -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Initial server configuration](#initial-server-configuration)
- [Entering administration page](#entering-administration-page)
- [Access Management](#access-management)
- [Server configuration](#server-configuration)
- [Preferences](#preferences)
<!-- END doctoc -->


Upon launching the application for the first time, it necessitates an initial setup process. This setup primarily involves configuring specific aspects of the application to ensure optimal functionality.

## Initial server configuration

The initial configuration is a vital step to ensure that the application functions correctly and according to your preferences.

The base application settings require specific essential configurations on initial launch. This includes the following components: administrator account, server info, and base application behavior.

![Server configuration](images/initial-config-server-configuration.png)

## Entering administration page

After the initial server configuration, you can log in as an administrator:

* If the authentication is enabled: **Settings (top right corner, the cog icon) -> login**
* Another option is to enter the `/#/admin` page
 
  ![Login form](images/login-form.png)
If you see the error "Unsupported authentication provider: local" then you need to enable local authentication in the server configuration and restart the server: [Server Configuration Documentation](Server-configuration):

```json
"enabledAuthProviders": [
  "local"
]
```

After successful authentication with the administrator account, you can enter the **Administration** page:

* via menu: **Settings (top right corner, the cog icon) -> Administration**
* Directly go to `/#/admin` page

## Access Management
On the administration page, select the **Users and Teams** tab.

- In the **Users** tab, you can create, delete, and edit users. For details, see [Users](Users).
- In the **Teams** tab, you can manage team memberships and permissions. For details, see [Teams](Teams).

## Server configuration
On the administration page, select the **Server configuration** tab. On the **Server configuration** tab, you can edit the base application settings. You can read more about it [here](Server-configuration-administration).

## Preferences

On the administration page, select the **Preferences** tab. On the **Preferences** tab, you can customize settings for
the interface, Data Viewer, SQL Editor, and Tools. You can find initial guidelines
in [Preferences](Local-Preferences) article.