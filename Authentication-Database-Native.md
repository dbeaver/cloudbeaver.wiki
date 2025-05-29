<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Settings](#settings)
<!-- END doctoc -->


## Overview

CloudBeaver includes support for Database Native authentication, enabling secure connections to your databases.

![](images/auth_methods/Database_Native/database-native-authentication-configuration.png)

## Settings

Here are the steps to configure Database Native authentication:

1. From the **Authentication** dropdown menu, select the **Database Native** method.
2. Enter the username and password that are associated with your database in the **Username** and **Password** fields
   respectively.

    > **Tip**: If you check the **Save credentials for the current user** option, you will not be asked to input your
    > credentials every time you connect. For more details on connection settings,
    > see [Create Connection](Create-Connection).

3. Once you have input your credentials, click the **Test** button to verify your settings. If everything is 
   configured correctly, CloudBeaver should now be able to connect to your database using the Database Native
   authentication method.