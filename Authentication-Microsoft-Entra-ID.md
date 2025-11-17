<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.

<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
<!-- END doctoc -->

CloudBeaver includes support for Microsoft Entra ID authentication, enabling secure connections to your databases.

![](images/auth_methods/Entra_ID/entra-id-authentication-configuration.png)

> To use Microsoft Entra ID authentication for database connections, sign in to CloudBeaver through the **Microsoft
Entra ID** provider. Azure authentication works only within an active Entra ID session. For setup details,
> see [Set up Microsoft Entra ID provider](Microsoft-Entra-ID-authentication).

## Settings

Here are the steps to configure Microsoft Entra ID authentication:

1. From the **Authentication** dropdown menu, select the **Microsoft Entra ID** method.

2. Click the **Authenticate** button that appears. You’ll be prompted to log in through Azure.

    - Alternatively, log in using the [Entra ID](Microsoft-Entra-ID-authentication) identity provider directly.

3. If necessary, provide the **Azure Group Name** for group-based access.


4. Once you have input database connection details, click the **Test** button to verify your settings. If
   everything is configured correctly, CloudBeaver should now be able to connect to your database using the Microsoft
   Entra ID authentication method.
   
    > **Tip**: If you check the **Save credentials for the current user** option, you will not be asked to input your credentials
    > every time you connect. For more details on connection settings, see [Create Connection](Create-Connection).