<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Import users](#import-users)
<!-- END doctoc -->

### Overview

You can import users from a third-party system to preconfigure access.

This feature supports the following identity providers:

- **[Microsoft AzureAD](Microsoft-Entra-ID-authentication)**
- **[Okta OpenID](Okta-OpenID-Authentication)**
- **[Google](Google-authentication)**
- **[LDAP](LDAP-Authentication)**

> **Tip**: Make sure at least one provider is configured before importing users.

### Import users

1. Go to **Settings -> Administration -> Users and Teams**
2. Click **+ Import**. This opens the import form.

    ![](images/administration/access_management/users.png)

3. In the form, choose a provisioning provider.

    ![](images/administration/access_management/users_importing.png)

4. Click **Get Users List**. If not logged in, you'll be prompted to authenticate with the selected provider.

5. After loading, select the users you want to import. The selected users will appear in the table on the right.


6. Click **Import**. The users will be added to the system and shown in the list.

     > For more details on user management, see [Users](Users).