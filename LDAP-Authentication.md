<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Configuration steps for Enterprise, AWS and Team Editions](#configuration-steps-for-enterprise-aws-and-team-editions)
  - [Step 1: Enabling LDAP Authentication](#step-1--enabling-ldap-authentication)
  - [Step 2: Adding an Identity Provider](#step-2--adding-an-identity-provider)
  - [Step 3: Logging in](#step-3--logging-in)
- [Configuration steps for CloudBeaver Community Edition](#configuration-steps-for-cloudbeaver-community-edition)
<!-- END doctoc -->

### Overview

LDAP (Lightweight Directory Access Protocol) is a protocol designed to manage and access distributed directory
information services over an Internet Protocol network. LDAP is used to store and retrieve data in a hierarchical
directory structure, such as usernames and passwords, organizational units, and configuration settings. It facilitates
directory management and authentication processes, allowing for a centralized approach to maintaining user credentials
and policy settings. For comprehensive guidance on configuring and managing LDAP, refer to
the [official LDAP documentation](https://ldap.com/).

### Configuration steps for Enterprise, AWS and Team Editions

#### Step 1: Enabling LDAP Authentication

1. As an administrator, go to **Settings -> Server Configuration**.

2. Find and activate the **LDAP** option in the Configuration section.

    ![](images/authentication/ldap/ldap-enable.png)

3. Save the changes.

#### Step 2: Adding an Identity Provider

1. As an administrator, navigate to **Settings -> Identity Providers**.

2. Click on the **+ Add** button.

3. Fill in the following fields:

    ![](images/authentication/ldap/ldap-identity-provider.png)


   | Field                            | Description                                                                                                                                                |
   |----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
   | **Provider**                     | Select `LDAP` from the dropdown menu.                                                                                                                      |
   | **ID**                           | Enter a unique identifier for the configuration.                                                                                                           |
   | **Configuration name**           | Enter a descriptive name for this configuration.                                                                                                           |
   | **Description**                  | Provide a brief description of this identity provider configuration.                                                                                       |
   | **Icon URL**                     | Enter the URL of an icon to represent this provider.                                                                                                       |
   | **Disabled**                     | Leave unchecked to enable this identity provider.                                                                                                          |
   | **Host**                         | Enter the server hostname or IP address where LDAP authentication is handled.                                                                              |
   | **Port**                         | Specify the port number used for LDAP communication.                                                                                                       |
   | **Base Distinguished Name**      | Enter the Base DN (Distinguished Name) for LDAP queries. Should be provided in the format appropriate for your LDAP directory, such as `dc=example,dc=com` |

> **Tip**: You can specify organizational units within the Base Distinguished Name to streamline access, such
> as `ou=unit1,dc=example,dc=com`. These can be set during the Identity Provider setup or during login in CloudBeaver.

4. Click on the **Create** button.

#### Step 3: Logging in

1. With the **LDAP** configuration now established, proceed to the login screen.

2. Select the **LDAP** authentication method.

   ![](images/authentication/ldap/ldap-authentication.png)

3. In the **Unit paths** field, enter the LDAP unit paths separated by commas. This specifies the organizational units
   within the LDAP structure that your user credentials belong to. For example, if you are part of "unit1" and "unit2",
   enter `ou=unit1,ou=unit2`.

> **Note**: If you have already specified organizational unit paths in the **Base Distinguished Name** during the setup
> of your LDAP configuration, it is not necessary to fill them again in the **Unit paths** during login. However, this
> approach is more beneficial when managing a single user or a small number of users. For environments with multiple
> users spread across different units, it is recommended to specify the appropriate organizational units directly in
> the **Unit paths** field during login to ensure accurate user authentication and directory navigation.

4. Fill in your **User name** and **User password** to log in.

### Configuration steps for CloudBeaver Community Edition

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
      "ldap-port": "1322",
      "ldap-dn": "dc\u003dEXAMPLE,dc\u003dCOM"
    }
  }
]
```

> **Important**: Ensure that the `provider` is set to `ldap`.

5. After editing the configuration file, restart CloudBeaver for the changes to take effect.

6. [Log in](#step-3-logging-in).