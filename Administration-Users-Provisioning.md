<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Provisioning](#provisioning)
<!-- END doctoc -->

Users can be provisioned from the third-party system. This is useful when you want to pre-configure access for users.

**Supported providers:**
1. Microsoft AzureAD
2. Okta OpenID
3. Google OpenID

### Provisioning
You can find the `+ Import` button on the Users management page in administration. (**only in Enterprise products**)

![Users](https://github.com/dbeaver/cloudbeaver/wiki/images/administration/access_management/users.png)

Click on this button will open users importing form.

![Users](https://github.com/dbeaver/cloudbeaver/wiki/images/administration/access_management/users_importing.png)

To import users, you need to select users provisioning provider and click `Get Users List`. So that you know, you need to configure at least one supported provider before.

You will be asked to log in with the selected provider (in case you haven't logged in before) to load users.

After loading users, You can select users to import and verify them in the table on the right side.
In the **Team Edition**, you must also select the role assigned to users.

To confirm importing, click on the `Import` button. Users will appear in the table.