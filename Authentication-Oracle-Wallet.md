<!-- frontmatter client=Web description="Learn how to configure Oracle Wallet authentication with CloudBeaver, enabling secure connections to your databases." keywords="dbeaver oracle wallet" headline="DBeaver Documentation | Authentication Oracle Waller" -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Settings](#settings)
<!-- END doctoc -->

### Overview

CloudBeaver includes support for Oracle Wallet authentication, enabling secure connections to your databases.

![](images/auth_methods/Oracle_wallet/oracle-wallet-authentication-configuration.png)

### Settings

Here are the steps to configure Oracle Wallet authentication:

1. From the **Authentication** dropdown menu, select the **Oracle Wallet** method.

2. Create an Oracle wallet if you do not already have one. For more information, see the official Oracle
   documentation: [Oracle Wallet Configuration Guide](https://docs.oracle.com/middleware/1213/wls/JDBCA/oraclewallet.htm#i1032267).

    > **Tip**: For CloudBeaver, the Oracle Wallet files must be provided as a zip archive.

3. Enter the username and password that are associated with your database in the **User name** and **User password**
   fields respectively.

    > **Tip**: If you check the **Save credentials for the current user** option, you will not be asked to input your
    credentials every time you connect. For more details on connection settings, see [Create Connection](Create-Connection).

4. Once you have input your credentials, click the **Test** button to verify your settings. If everything is
   configured correctly, CloudBeaver should now be able to connect to your database using the Oracle Wallet
   authentication method.