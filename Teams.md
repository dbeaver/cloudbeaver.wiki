<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Team creation](#team-creation)
  - [Predefined Team types](#predefined-team-types)
- [User management](#user-management)
  - [Check who assigned a membership](#check-who-assigned-a-membership)
- [Connection management](#connection-management)
  - [Synchronize team memberships](#synchronize-team-memberships)
  - [Troubleshooting mismatches](#troubleshooting-mismatches)
<!-- END doctoc -->


The CloudBeaver provides a team management feature, allowing administrators to create and manage teams. This feature is
integral for organizing users into groups and controlling their access to various databases.

Teams can also be linked to external identity providers, enabling automatic user assignment based on group information
received during login.

![](images/team_creation/team-creation-overview.png)

## Team creation

To create a new team, follow these steps:

1. Navigate to the **Settings -> Administration -> Users and Teams -> Teams**.
2. Click on the **+ Add** button.
3. Fill in the necessary details in the provided fields.

![](images/team_creation/team-creation.png)

| Field Name                       | Description                                           | Additional Info                                                                           |
|----------------------------------|-------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **Team ID**                      | A unique identifier for the team.                     |                                                                                           |
| **Team Name**                    | The name of the team.                                 |                                                                                           |
| **Description**                  | A brief description of the team and its purpose.      |                                                                                           |
| **Permissions**                  | Access level for team members                         | **Admin Full Access** grants full access to CloudBeaver settings                          |
| **Parameters** ![](images/commercial.png 'Available only in PRO') | For group mapping and other metadata, e.g. AWS roles  | See [Integration with identity providers](#auto-mapping-of-users-from-identity-providers) |

> **Note**: The **Parameters** section is available only after you configure at least one [identity provider](Authentication-methods).

### Predefined Team types

CloudBeaver includes two predefined Team types:

| Types   | Description                                                                                                                        | 
|---------|------------------------------------------------------------------------------------------------------------------------------------|
| `admin` | Members of this Team have full administrative privileges within CloudBeaver.                                                       |
| `user`  | This Team is for regular users. Administrators assign access to databases (in **Team Edition**, access to projects) to this team.  |

> **Tip**: Administrators can configure the predefined types in the Server Settings. For more information,
> see [Initial data configuration](Initial-data-configuration).

## User management

To change team memberships, open the team's **Users** tab:

1. Select the users whose membership you want to change.
2. Select **Grant** to add them to the team or **Revoke** to remove them.
3. Select **Save**.

![](images/team_creation/add-users-to-the-team.png)

> **Tip**: One user can be a member of a multiple Teams.

### Check who assigned a membership

As an administrator, go to **Settings -> Administration -> Users and Teams -> Teams**. Select a team and open its
**Users** tab. The **Granted by** column shows who assigned each membership. For the default team, the tab shows an
automatic membership message instead of the user list.

> For information on the membership labels, see [Check a user's team memberships](Users#check-a-users-team-memberships).

## Connection management

In the Connections tab, you can manage which connections are available to the Team:

- To add connections to the Team, click **Edit**, choose the desired connections, and then click **Add**.
- To remove connections from the Team, select the connection and click **Delete**.

![](images/team_creation/add-connections-to-the-team.png)

<!-- PRO versions: [EE, AWS] start -->
<!--


## Permission management

Permissions control what actions users can perform in the **Data Editor** and **SQL Editor**.  

There are two levels of permissions:  

- [**Global permissions**](Global-Permissions) - define the default rights for all teams and users, except administrators.  
- **Team permissions** - allow you to customize rights for each team individually. Team permissions override the global defaults.

In the **Permissions** tab of a team, administrators can configure what actions team members are allowed to perform:  

| Permission               | Description                                       | Related articles              |
|--------------------------|---------------------------------------------------|-------------------------------|
| **Data copy**            | Allows users to copy data from the Data Editor    | [Data Editor](Data-editor) |
| **Data edit**            | Allows users to edit data in the Data Editor      | [Data Editor](Data-editor) |
| **Data export**          | Allows users to export data from the Data Editor  | [Data export](Data-export) |
| **Data import**          | Allows users to import data using the Data Editor | [Data import](Data-import) |
| **SQL script execution** | Allows users to execute custom SQL scripts        | [SQL Editor](SQL-Editor)   |

![](images/team_creation/add-permissions-to-the-team.png)

Team permissions have priority over global permissions. Each team can have its own set of permissions, managed
independently.

When you change the global defaults, these updates are applied automatically to all teams that are still using the
defaults. Teams with custom permissions set by an administrator are not affected.

## Auto mapping of users from identity providers

You can link Teams to external identity providers. This allows CloudBeaver to assign users to Teams automatically based
on group or role information provided at login.

### Configuration steps

1. In the Identity Providers settings, specify the attribute or value used to identify user groups or roles.

    > **Important**: CloudBeaver reads this exact attribute during login. If it’s missing or misconfigured, Team
    > assignment won’t work.

     ![](images/team_creation/value-used-to-identify-user-groups.png)

2. In the Team's **Parameters** settings, enter the exact group ID you expect from the provider. Use your provider's
   tools to inspect the token and find the actual group IDs being sent. Some providers return non-human-readable IDs (
   e.g., UUIDs).

    ![](images/team_creation/group-parameter.png)

    | Provider parameter     | Expected value                  | Example value                                        | Related articles                                                                               |
    |------------------------|---------------------------------|------------------------------------------------------|------------------------------------------------------------------------------------------------|
    | **Microsoft Entra ID** | UUID of group                   | `73ab4df0-b4b4-4449-a2cd-1874923871049278`           | [Microsoft Entra ID](Microsoft-Entra-ID-authentication)                                     |
    | **AWS Role ARN**       | ARN of assumed role             | `arn:aws:iam::123456789012:role/DBRole`              | [AWS OpenID](AWS-OpenID-Authentication), [via Okta](AWS-OpenID-database-access-via-Okta) |
    | **SAML Group ID**      | External group name or ID       | `Admins` or `b274cd83-331a-4e4e-9b8f-92f123456789`   | [SAML configuration](SAML)                                                                  |
    | **Okta Group ID**      | Group name or internal ID       | `00g63lwgl1qHdgDfZ0x7`                               | [Okta OpenID](Okta-OpenID-Authentication)                                                   |
    | **LDAP Group name**    | Group common name               | `cn=Developers`                                      | [LDAP](LDAP-Authentication)                                                                 |
    | **OpenID Group ID**    | Group name or internal group ID | `dev-team` or `8e4b9ff4-11f3-4f17-902e-e9e5c1c2043a` | [OpenID configuration](OpenID)                                                              |

3. When a user logs in through the identity provider (e.g., Okta, Entra ID), CloudBeaver receives an authentication
   token. This token includes user details, such as group or role claims. If any value in the configured attribute (like
   `groups`) matches a Team **Parameter**, the user is automatically added to that Team and inherits its permissions.

    > **Important**:
    > 
    > - Attribute name (e.g., `groups`) must be configured in the identity provider settings
    > - The value in the Team must match the token value exactly
    > - Group IDs may not be human-readable - use display names with caution
    > - Any string format is accepted
    > - Some providers (e.g., Azure) may limit the number of groups sent in the token


-->
<!-- PRO versions: [EE, AWS] end -->

### Synchronize team memberships

When a user signs in through an identity provider configured for team mapping, CloudBeaver adds them to teams that
match the groups the provider reports. If the provider supplies a complete group list, CloudBeaver removes memberships
from that provider when the user no longer belongs to the mapped groups. Manual assignments stay in place and keep the
**Administrator** label, even when the provider reports a matching group.

After an upgrade, some existing memberships show **Unknown source**. When the provider confirms a matching group at sign-in,
CloudBeaver changes the membership source to **Auth provider**. If the provider doesn't confirm a match, CloudBeaver
keeps the membership as **Unknown source**.

> **Example**: Two users belong to the same group mapped to the `Analysts` team. An administrator adds one user to the
> team before they sign in. The provider assigns the other user's membership. If both users leave the group, the next
> sign-in with an updated group list removes only the provider-assigned membership.

### Troubleshooting mismatches

If users aren't assigned to a Team after login, check the following:

- **Incorrect group ID**: The value in Team parameters must exactly match the one sent in the token. Display names
  usually won’t work—use raw IDs (e.g., UUID, ARN).
- **Wrong attribute name**: Make sure the identity provider is configured to include the correct attribute (e.g.,
  `groups`, `roles`) in the token.
- **Missing group claim**: Some providers don’t send group claims by default. You may need to explicitly add them in the
  provider settings.
- **Group limit**: Azure AD and some other providers may limit the number of groups included in the token (e.g., 150).
  Users beyond the limit won’t be mapped.
- **Session not refreshed**: Ask the user to sign out and sign back in through the identity provider.