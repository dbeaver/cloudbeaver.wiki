<!-- META products: [CE, EE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [License manager](#license-manager)
  - [Manager assignment](#manager-assignment)
  - [Add managers](#add-managers)
  - [Remove a manager](#remove-a-manager)
- [License usage data](#license-usage-data)
- [Manage users](#manage-users)
  - [Assign users manually](#assign-users-manually)
  - [Import users from CSV](#import-users-from-csv)
  - [Remove users](#remove-users)
- [Reassign license](#reassign-license)
<!-- END doctoc -->


Manage your CloudBeaver license in the user portal after purchase. You can assign managers, add users to group licenses,
monitor usage, and reassign it.

## License manager

A license manager is a user who can manage a license. Managers have the same permissions as the license owner, except
order information and transferring the license to a new owner.

Managers can:

- [add](#add-managers) or [remove](#remove-a-manager) other managers
- [manage users](#manage-users)
- view [license usage data](#license-usage-data)
- renew, expand, or [reassign the license](#reassign-license)

### Manager assignment

If a reseller specifies an end user during checkout, that user becomes a license manager automatically. The assigned
user gets access immediately after purchase.

If you purchase directly:

- the buyer becomes the license owner
- no managers are added automatically
- you can add managers manually in the user portal, or [contact our support team](CloudBeaver-customer-technical-support-information)

### Add managers

1. Open the **Licenses** tab.

   ![](images/license/tab.png)

2. Select a license from the list.
3. In the license details, go to **License manager(s)**.
4. Click **Set license manager**.

    ![](images/license/set-license-manager.png)

5. In the dialog, enter the user's email.
6. Click **Add** to include more users if needed.

    - You can add any number of managers.
    - You can add multiple emails before saving.
    - If the user doesn't have an account, DBeaver creates one automatically.
    - The user receives an email with access details.

    ![](images/license/set-license-manager-email.png)

7. Click **Save**.

### Remove a manager

1. Open the **Licenses** tab.

   ![](images/license/tab.png)

2. Select a license from the list.
3. In the license details, go to **License manager(s)**.
4. Click **Set license manager**.

    ![](images/license/set-license-manager.png)

5. Click the remove icon next to the user.

    ![](images/license/set-license-manager-email.png)

6. Click **Save**.

    - The user loses access to the license.
    - The user receives a notification email.

> **Tip**: A license manager can't remove themselves from the license.

## License usage data

License managers and license owners can check how a license is used - who uses CloudBeaver, when, and from which
environment.

1. Open the **Licenses** tab.

    ![](images/license/tab.png)

2. Select a license.
3. Click **Show license usage**.
4. The **Recent license usage** table opens.

    ![](images/license/show-license-usage.png)


> **Warning**: Usage data is collected only when CloudBeaver has network access. If CloudBeaver can't connect
> to the network (for example, blocked by a firewall), no data is sent. The table will be empty.

<div></div>

> **Tip**: Only license owners and license managers can access license usage data. Regular group license users can't
> view it.

## Manage users

Add users to a license and manage access for your team.

> **Tip**: You can assign multiple [license managers](#add-managers) for the same group license. Each of them can manage
> the list of users independently.

![](images/license/as-group.png)

### Assign users manually

1. Open the **Licenses** tab.

    ![](images/license/tab.png)

2. Select a group license.
3. In the license details, go to **Group license users**.

    ![](images/license/as-group.png)

4. Enter user details:

    - **Email or username**
    - **First and last name**

5. Click **Add** to include more users if needed.
6. (Optional) Keep **Inform license user by email** enabled to notify users.
7. Click **Save**.

Users get access to the license in their account and can [import it](How-to-Import-License#import-from-email). They
can't change license settings.

If a user doesn't have an account, the portal creates one automatically. They receive an email to set a password.

### Import users from CSV

If you have many users to add, upload them from a CSV file instead of adding them one by one.

1. Open the **Licenses** tab.

    ![](images/license/tab.png)

2. Select a group license.
3. In the license details, go to **Group license users**.
4. Click **Import from CSV**.
5. Upload your CSV file containing the user details.

    ![](images/license/import-from-csv.png)


Each line is one user.

> **Example**:
>
> ```csv
> alice@dbeaver.com;Alice Cooper
> user-bob;Bob Bundy
> ```

### Remove users

1. Open the **Licenses** tab.

    ![](images/license/tab.png)

2. Select a group license.
3. In the license details, go to **Group license users**.
4. Click the remove icon next to the user.

    ![](images/license/remove-users.png)

5. Click **Save**.

When a user is removed, they receive a notification email.

## Reassign license

Reassign a license when you need to transfer it to another user, for example if the current user no longer needs access.

1. Open the **Licenses** tab.

   ![](images/license/tab.png)

2. Click the **Assignment** subtab.

   ![](images/license/tab-assign.png)

3. Click the action icon in the row of the license you want to reassign.
4. In the pop-up window, enter the new license end user's details.

   ![](images/license/form.png)

5. Click **Save**.

> **Tip**: If you have many users to add, upload them from a [**CSV** file](#import-users-from-csv) instead of adding
> them one by one.