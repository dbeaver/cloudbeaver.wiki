<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Configuration steps](#configuration-steps)
  - [Step 1: Enabling LDAP Authentication](#step-1--enabling-ldap-authentication)
  - [Step 2: Adding an Identity Provider](#step-2--adding-an-identity-provider)
  - [Step 3: Logging in](#step-3--logging-in)
- [Configuration steps for CloudBeaver Community Edition](#configuration-steps-for-cloudbeaver-community-edition)
<!-- END doctoc -->


LDAP (Lightweight Directory Access Protocol) is a protocol designed to manage and access distributed directory
information services over an Internet Protocol network. LDAP is used to store and retrieve data in a hierarchical
directory structure, such as usernames and passwords, organizational units, and configuration settings. It facilitates
directory management and authentication processes, allowing for a centralized approach to maintaining user credentials
and policy settings. 

> For comprehensive guidance on configuring and managing LDAP, refer to
> the [official LDAP documentation](https://ldap.com/).

## Configuration steps
> **Note**: UI-based LDAP configuration is available only in Enterprise Edition and AWS Edition. For Community Edition
> setup,
> see [Configuration steps for CloudBeaver Community Edition](#configuration-steps-for-cloudbeaver-community-edition).
### Step 1: Enabling LDAP Authentication

1. As an administrator, go to **Settings -> Server Configuration**.

2. Find and activate the **LDAP** option in the Configuration section.

    ![](images/authentication/ldap/ldap-enable.png)

3. Save the changes.

### Step 2: Adding an Identity Provider

1. As an administrator, navigate to **Settings -> Identity Providers**.

2. Click on the **+ Add** button.

3. Fill in the following fields:


    ![](images/authentication/ldap/ldap-identity-provider.png)

    | Field                                  | Description                                                                                                                                                                                                                                                                                 | Parameters used to configure LDAP in the CloudBeaver Community |
    |----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
    | **Provider Type**                           | Select `LDAP` from the dropdown menu.                                                                                                                                                                                                                                                       |                                                                |
    | **ID**                                 | Enter a unique identifier for the configuration.                                                                                                                                                                                                                                            |                                                                |
    | **Configuration name**                 | Enter a descriptive name for this configuration.                                                                                                                                                                                                                                            |                                                                |
    | **Description**                        | (Optional) Provide a brief description of this identity provider configuration.                                                                                                                                                                                                             |                                                                |
    | **Icon URL**                           | (Optional) Enter the URL of an icon to represent this provider.                                                                                                                                                                                                                             |                                                                |
    | **Disabled**                           | (Optional) Leave unchecked to enable this identity provider.                                                                                                                                                                                                                                |                                                                |
    | **Host**                               | Enter the server hostname or IP address where LDAP authentication is handled.                                                                                                                                                                                                               | `ldap-host`: ""                                                |
    | **Port**                               | Specify the port number used for LDAP communication. Default port is `389` for standard mode, `636` for SSL. If your server uses a Global Catalog, we generally recommend using `3268` (standard) or `3269` (SSL), if those ports are available in your environment.                            | `ldap-port`: ""                                                |
    | **User identifier attribute**          | Enter the attribute used to uniquely identify LDAP users in their Distinguished Name (DN). Default value in PRO versions is `cn`.                                                                                                                                                           | `ldap-identifier-attr`: ""                                     |
    | **Base Distinguished Name**            | (Optional) Enter the Base Distinguished Name (DN) for LDAP queries. It should be in the format appropriate for your LDAP directory, such as `dc=example,dc=com`. If not explicitly specified, this value will be automatically appended to the end of the **User DN** during authorization. | `ldap-dn`: ""                                                  |
    | **Bind User DN**                       | (Optional) Enter the Distinguished Name (DN) of the user who has permissions to search for entries (e.g., users) in the directory. This user will be used to verify access to the application with the specified filter. The bind user is required if you want to log in with something other than the full DN. | `ldap-bind-user`: ""                                           |
    | **Bind User Password**                 | (Optional) Enter the password associated with the Bind User DN account. Bind User DN and Bind User Password are both mandatory if you want to log in with something other than the full DN.                                                                                                 | `ldap-bind-user-pwd`: ""                                       |
    | **User Filter**                        | (Optional) Specify the criteria for searching user entries. The filter must always be written in parentheses. Logical operators are supported. Bind User DN and Bind User Password must be configured for this field to work.                                                               | `ldap-filter`: "()"                                            |
    | **User login parameter**               | (Optional) Enter the LDAP attribute to be used as the user login. The attribute must be unique. This parameter enables users to log in with the specified LDAP attribute (such as `sAMAccountName`). Bind User DN and Bind User Password must be configured for this field to work.         | `ldap-login`: ""                                               | 
    | **Enable SSL**                         | (Optional) Enables LDAPS (LDAP over SSL/TLS). Set to `true` to enable SSL encryption for LDAP communication.                                                                                                                                                                               | `ldap-enable-ssl`: true                                        |
    | **Certificate (PEM format)**           | (Optional) Provide the SSL certificate in `base64` format to trust the LDAP server.                                                                                                                                                                                                        | `ldap-ssl-cert`: ""                                            |
    | **Referral handling**                  | (Optional) Define how LDAP referrals to other servers are handled, for example when part of your directory (e.g., `dc=us`) is stored on another domain controller. Use `follow` to follow referrals to other domains, or `ignore` to skip them. Default is `ignore`.                        | "ldap-referral": "ignore"                                      |
    | **First name field** ![](images/commercial.png 'Available only in PRO') | (Optional) Enter the name of the LDAP attribute used for the user's first name (e.g., `fn`). This attribute will be automatically detected during user provisioning.                                                                                                                        | `ldap-first-name-field`: "" |
    | **Last name field** ![](images/commercial.png 'Available only in PRO')  | (Optional) Enter the name of the LDAP attribute used for the user's last name (e.g., `ln`). This attribute will be automatically detected during user provisioning.                                                                                                                         | `ldap-last-name-field`: ""  |

4. Click on the **Create** button.

    > **Tip**: You can specify organizational units within the Base Distinguished Name to streamline access, such
    > as `ou=unit1,dc=example,dc=com`. These can be set during the Identity Provider setup or during login in CloudBeaver.
    > For automatic mapping of **Teams** to LDAP groups, fill in the **LDAP Group name**
    > field. Use the `cn` attribute containing one of the following: `memberOf`, `member`, `uniqueMember`, or
    > `gidNumber`. For example, if you specify `cn=groupName` in **LDAP Group name**, only users whose `member` attribute
    > is listed in `cn=groupName` will be mapped.

### Step 3: Logging in

1. With the **LDAP** configuration now established, proceed to the login screen.

2. Select the **LDAP** authentication method.

    ![](images/authentication/ldap/ldap-authentication.png)

3. In the **User login** field, enter the Distinguished Name (DN) of the user who is logging in. This specifies the exact
   entry within the LDAP directory associated with your user account.

    > **Tip**: If the **User login parameter** was configured during the setup, you can alternatively enter the value of
    the specified login attribute instead of the full **User DN**.
   
4. Enter your **User password** in the corresponding field to authenticate.

    > **Note**: If the **Base Distinguished Name** was specified during the setup of your LDAP configuration, it will be
    automatically appended to the **User DN** if not explicitly included. This can simplify the login process, especially
    when managing multiple users.

5. After entering the required information, click **Login** to access the application.

## Configuration steps for CloudBeaver Community Edition

In CloudBeaver Community Edition, configuration settings are not accessible through the user interface (UI).
Instead, settings must be configured directly within the workspace configuration file.

**Steps to configure LDAP in Community Edition**:

1. As an administrator, go to **Settings -> Server Configuration** and activate the **LDAP** option in the Configuration
   section.
2. Locate either the `.cloudbeaver.runtime.conf` file to configure LDAP for the current workspace or
   the `.cloudbeaver.conf` file to set the LDAP provider for all newly created workspaces. More details can be found in
   the [server configuration guide](Server-configuration).
3. Open the file with a text editor to modify or add LDAP configurations.
4. Insert the following configuration snippet into your configuration file under the `app.authConfigurations` section.
    Adjust the parameters according to your LDAP server details.

    The `ldap-first-name-field` and `ldap-last-name-field` parameters identify the LDAP attributes that contain the
    user's first and last names. Replace `givenName` and `sn` with the attribute names used by your directory. These
    parameters correspond to the **First name field** and **Last name field** controls in the commercial-edition UI.
    CloudBeaver reads these attributes when the user logs in for the first time and stores the names in the user profile.
    Users can see the names in the **User Info** tab. Administrators can see them in **Administration -> Users**, in the
    user's **Info** tab under **User meta parameters**.

    ```json
    "authConfigurations": [
          {
            "id": "ldap",
            "provider": "ldap",
            "displayName": "LDAP",
            "disabled": false,
            "iconURL": "",
            "description": "",
            "parameters": {
            "ldap-host": "ldap.example.com",
            "ldap-port": "1389",
            "ldap-login": "AttributeName",
            "ldap-dn": "ou=users,dc=company,dc=com",
            "ldap-enable-ssl": true,
            "ldap-ssl-cert": "your_cert_in_base64_format",
            "ldap-referral": "ignore",
            "ldap-identifier-attr": "cn",
            "ldap-bind-user": "cn=serviceAccount1,ou=serviceAccounts,dc=company,dc=com",
            "ldap-bind-user-pwd": "serviceAccount1password",
            "ldap-filter": "(givenName=*)",
            "ldap-first-name-field": "givenName",
            "ldap-last-name-field": "sn"
          }
        ]
    ```
   
     > **Important**: Ensure that the `provider` is set to `ldap`.

5. After editing the configuration file, restart CloudBeaver for the changes to take effect.

6. [Log in](#step-3-logging-in).
