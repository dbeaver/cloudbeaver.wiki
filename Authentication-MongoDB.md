<!-- frontmatter client=Web te_description="Set up MongoDB authentication in Team Edition's web interface. Configure connection credentials and security settings for your databases." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.

<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
<!-- END doctoc -->

CloudBeaver is fully compatible with the MongoDB authentication method, offering you a secure way to access
your MongoDB databases.

![](images/auth_methods/MongoDB/mongodb-authentication-configuration.png)

## Settings

Here are the steps to configure MongoDB authentication:

1. Start by [creating a connection](Create-Connection) for MongoDB.

2. Enter the username and password in the **Username** and **Password** fields respectively.

    > **Tip**: If you check the **Save credentials for the current user** option, you will not be asked to input your
    > credentials every time you connect. For more details on connection settings, see [Create Connection](Create-Connection).

3. From the **Mechanism** dropdown menu, select an option. The following table outlines the available authentication
   mechanisms:

    | Mechanism         | Description                                                                                                                                 |
    |-------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | **SCRAM-SHA-1**   | A password-based authentication mechanism using SHA-1 hashing algorithm. Suitable for securing data transmissions.                          |
    | **SCRAM-SHA-256** | An upgraded version of `SCRAM-SHA-1`, using the stronger `SHA-256` hashing algorithm. Offers enhanced security.                             |
    | **MONGODB-CR**    | A protocol specific to MongoDB, utilizing a challenge-response mechanism for authentication.                                                |
    | **PLAIN**         | A simple, unencrypted password-based authentication mechanism. Not recommended for production environments due to security vulnerabilities. |
    | **GSSAPI**        | Based on the Kerberos protocol, this mechanism offers secure password authentication.                                                       |
    | **NONE**          | No authentication is required. This method should only be used in secure, isolated environments.                                            |

    > You can read more about these mechanisms on the [MongoDB documentation](https://www.mongodb.com/docs/drivers/go/current/fundamentals/auth/) page.

4. Fill in the additional fields as necessary.

    | Field           | Description                                                                              |
    |-----------------|------------------------------------------------------------------------------------------|
    | **Source**      | The authentication database to use. Typically, this is `admin` for administrative users. |
    | **Replica Set** | Required when your MongoDB setup includes a replica set.                                 |

5. Once you have input your credentials, click the **Test** button to verify your settings. If everything is
   configured correctly, CloudBeaver should now be able to connect to your database using the MongoDB authentication method.