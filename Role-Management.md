<!-- META products: [TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Role management](#role-management)
  - [Creating role](#creating-role)
  - [Updating role](#updating-role)
- [Initial role setup with identity providers](#initial-role-setup-with-identity-providers)
<!-- END doctoc -->


### Overview

This article details the Team Edition's role management procedures, covering creating and updating user roles across web
and desktop platforms. For more information about Roles, see [Roles in Team Edition](Roles-in-Team-Edition).

### Role management

The process of managing roles involves creating or modifying user accounts and differs slightly between the web and
desktop interfaces, primarily due to the user interface layout. 

> For more details on user management, see [Users](Users).

#### Creating role

**Web interface:**

1. As an administrator, begin the user creation workflow. Navigate to **Settings -> Administration -> Access Management
   -> Users**.
2. Click on the **+ Create** button to start creating a new user.
3. Select the desired role from the dropdown menu labeled **Role**.
   
   ![](images/te/roles/te-role-management.png)

4. Fill in the required information in the other fields provided.
5. Click on the **Create** button to create a new user.

**Desktop interface:**

1. As an administrator, begin the user creation workflow. Navigate to **Window -> Show View -> Administration**.
2. Select the **Users** tab.
3. Click on the **+ Create** button.
4. Select the desired role from the dropdown menu labeled **Role**.
   
   ![](images/te/roles/te-desktop-role-management.png)

5. Fill in the required information in the other fields provided.
6. Click on the **OK** button to create a new user.

#### Updating role

The process of updating a role is similar to [creating](#role-management) one, except you need to access an existing
user. 

**Web interface:**

1. As an administrator, navigate to **Settings -> Administration -> Access Management -> Users**.
2. Find the needed user.
3. Select the desired role from the dropdown menu labeled **Role**.

   ![](images/te/roles/te-updating-role.png)

4. Click on the **Save** button to save the changes.

**Desktop interface:**

1. As an administrator, navigate to **Window -> Show View -> Administration**.
2. Select the **Users** tab.
3. Find the related user.
4. Select the desired role from the dropdown menu labeled **Role**.

   ![](images/te/roles/te-desktop-updating-role.png)

5. Changes will be saved automatically.

> **Note:** After the administrator updates a user's role, the user will be prompted to apply the changes. Once
> confirmed, the permissions will be updated accordingly.

### Initial role setup with identity providers

Upon their first login, users accessing the system through Identity Providers are assigned the Viewer role. To modify
this, refer to the [updating role](#updating-role) section.

> For more information on Identity providers, see [Authentication methods](Authentication-methods).