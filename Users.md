<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Creating user](#creating-user)
  - [Local users](#local-users)
  - [Connection access](#connection-access)
  - [Enabling Federated authentication for local users](#enabling-federated-authentication-for-local-users)
  - [Managing users in CloudBeaver AWS Edition](#managing-users-in-cloudbeaver-aws-edition)
- [Editing user](#editing-user)
  - [Check a user's team memberships](#check-a-user's-team-memberships)
  - [Auth methods](#auth-methods)
  - [Enabled and disabled users](#enabled-and-disabled-users)
  - [Deleting a user](#deleting-a-user)
- [Export the user list](#export-the-user-list)
<!-- END doctoc -->


This article covers how to create and manage users in CloudBeaver. As an administrator, you can add local users,
edit their profiles, control access, and disable or delete accounts.

You'll find the user list under **Settings -> Administration -> Users and Teams -> Users**.

![](images/administration/access_management/users.png#generic-only)
<!--![](images/administration/access_management/users-team-edition.png#team-edition-only)-->

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--

## View license usage

The **License usage** section is collapsed by default. The summary shows the number of enabled users, the seat limit,
and any available seats.

Expand the section to view **Total users**, **Enabled users**, **Disabled users**, **License limit**, and
**Available seats**. The **All users** row summarizes all accounts.

-->
<!-- PRO versions: [EE, AWS, GCP] end -->

## Creating user

There are two types of users:

- **Local users**: Created by the Administrator.
- **AWS and Federated users**: These users are managed externally through AWS or federated identity providers and are
  authorized to access the system via Single Sign-On (SSO). ![](images/commercial.png 'Available only in PRO')
> For more information on Identity providers, see [Authentication methods](Authentication-methods).

### Local users

To create a new local user, follow these steps:

1. As an administrator, go to **Settings -> Administration -> Users and Teams -> Teams**.
2. Click on the **+ Create** button.
3. Fill in the necessary details in the provided fields.

    ![](images/administration/access_management/create_user_dialog.png)

    | Field Name                                       | Description                                      | Additional Info                                                                                                                                                                            |
    |--------------------------------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Username**                                     | Enter the desired username for the account.      |                                                                                                                                                                                            |
    | **User password**                                | Set a password for the account.                  | The user can change their password after initial setup.                                                                                                                                    |
    | **Repeat password**                              | Re-enter the password for verification.          |                                                                                                                                                                                            |
    | **User Status**                                  | Toggle to enable or disable the user.            | Default status is Enabled.                                                                                                                                                                 |
    | **User Team**                                    | (Optional) Assign the user to one or more teams. | A team defines the permissions a user has within the system. For more information on teams, see [Teams](Teams).  |
    | **First Name**                                   | (Optional) Provide the user's first name.        |                                                                                                                                                                                            |
    | **Last Name**                                    | (Optional) Provide the user's last name.         |                                                                                                                                                                                            |
    | **AWS Role ARN** ![](images/commercial.png 'Available only in PRO')               | (Optional) Enter the AWS Role ARN.               | For more information about AWS roles, see [AWS Settings](AWS-Settings).                                                                                                                 |
    | **Microsoft Entra ID User ID** ![](images/commercial.png 'Available only in PRO') | (Optional) Enter the Microsoft Entra ID.         | For more information, see [Microsoft Entra ID authentication](Microsoft-Entra-ID-authentication).                                                                                      |

4. To complete the process, click on the **Create** button. Once created, the user can be authenticated using local authentication methods. The user's permissions will be determined by their assigned profile.

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--


### Global permissions

Every non-administrator user is also subject to [Global permissions](Global-Permissions).  
These permissions define the baseline rights for all users, such as whether they can copy, edit, import, or export data.

Global permissions are configured by administrators under **Settings -> Administration -> Users and Teams -> Global Permissions**.


-->
<!-- PRO versions: [EE, AWS, GCP] end -->
<!-- PRO versions: [CE, EE, GCP] start -->

### Connection access

If necessary, you can provide the user with connection access. This setting can be found and adjusted within
the **Connection Access** tab. See the additional information on [Connection management](Create-Connection).

![](images/administration/access_management/user-connection-access.png)

> **Important**: User management is an important aspect of maintaining system security. Always ensure that users are granted
> only the access and permissions necessary for their tasks.

<!-- PRO versions: [CE, EE, GCP] end -->


### Enabling Federated authentication for local users

To allow a local user to authenticate through AWS/Federated auth methods, the local user's username must match the
user's email address, which will connect via SSO (Single Sign-On). This alignment is necessary for the federated
authentication process to succeed.

> **Note**: This step is crucial during user creation as the username cannot be changed later.

<!-- PRO versions: [EE, AWS, GCP] start -->
<!--


### AWS and Federated users

When a user logs in using AWS or Federated authentication for the first time, CloudBeaver
automatically creates a user profile. The server assigns the default team from its settings.

> **Note**: Administrators cannot create AWS or Federated users directly in the application. CloudBeaver
> only works with existing AWS and Federated users. 


-->
<!-- PRO versions: [EE, AWS, GCP] end -->
### Managing users in CloudBeaver AWS Edition

CloudBeaver AWS Edition is designed to support only [AWS and Federated users](#aws-and-federated-users), excluding
local user access. Therefore, it is not possible to create local users within this environment. Users must be imported
into the system.

> For more information, refer to [Administration Users Provisioning](Administration-Users-Provisioning).
## Editing user

The process of editing a user is similar to [creating](#creating-user) one, except you need to access an existing user.

When editing an existing user, you also have additional options:

### Check a user's team memberships

As an administrator, go to **Settings -> Administration -> Users and Teams -> Users**. Select a user and open
**Info**. In the **User team** section, check the caption next to each assigned team.

![](images/administration/access_management/user-team-membership.png#generic-only)
<!--![](images/administration/access_management/user-team-membership-team-edition.png#team-edition-only)-->

| Source             | How the user joined                                                                          |
|--------------------|----------------------------------------------------------------------------------------------|
| **Administrator**  | An administrator added the user manually                                                     |
| **Auth provider**  | The authentication provider confirmed that the user belongs to a mapped group                |
| **Default team**   | The server assigned the user automatically based on its settings                             |
| **Unknown source** | The user already belonged to the team before the upgrade, and the original source is unknown |

### Auth methods

In the **Auth Methods** tab, administrators can see and remove the authentication methods associated with a user. 

![](images/administration/access_management/user-authentication-methods.png)

You can remove an existing authentication method:

1. Select the desired method from the dropdown menu.
2. Click the **DELETE** button.

> **Tip**: If you need to restore local authentication for the user, navigate to the **Info** tab and assign a new
> password to the user. This action will re-enable local authentication.

### Enabled and disabled users

Admins can temporarily disable a user to block access without deleting the account.
To re-enable a user, select the **Enabled** checkbox in the user profile.

Disabled users are hidden by default. To view them, set **User status** to **DISABLED** or **ALL** in the filter above
the user list.

### Deleting a user

If you need to permanently remove a user from the system, you can do so through the **Delete** user option. When you
attempt to delete a user, a confirmation dialog will appear to ensure that this action is intentional.

1. To delete a user, select the **Delete** option.
2. Follow the prompts in the dialog to confirm the deletion.
   
    ![](images/administration/access_management/delete-user-dialog.png)

    > **Tip**: If you prefer to keep the user but prevent their access, consider using the **Disable** option in the
    dialog. Alternatively, you can disable a user by selecting the checkbox in the **Info** section of the user profile.

## Export the user list

> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- version 26.2 -->

You can export the user list to a CSV file straight from the administration area.

1. Go to **Settings -> Administration -> Users and Teams -> Users**.
2. Click the **Export to CSV** button (![](images/icons/export.png)) above the user
   list.
3. In the confirmation dialog, check which filters apply. The export includes only users matching the filters set above
   the list - username, status, and role. If no filters are set, all users are exported.
4. Click to confirm and download the file.

The CSV includes these columns:

| Column             | Description                                       |
|--------------------|---------------------------------------------------|
| **user**           | User ID                                           |
| **teams**          | Teams the user belongs to                         |
| **enabled**        | Whether the account is enabled                    |
| **auth methods**   | Linked authentication methods                     |
| **last login**     | Date and time of the last successful login        |
| **disable date**   | When the user was disabled                        |
| **disabled by**    | Who disabled the user                             |
| **disable reason** | Reason the user was disabled                      |

> **Tip**: The export isn't limited by size - it includes every user that matches the filters.
