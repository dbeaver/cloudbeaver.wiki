<!-- frontmatter client=Web -->
<!-- META products: [EE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Steps to reassign](#steps-to-reassign)
- [Manage group licenses](#manage-group-licenses)
  - [Import users from CSV](#import-users-from-csv)
<!-- END doctoc -->


After purchasing a set of CloudBeaver licenses, you have to assign each license to an end user. If an employee leaves the
company or the team that is using CloudBeaver, the license admin may need to reassign the license to another employee. You
can reassign the license to another user in your personal account.

## Steps to reassign

1. [Sign in](https://dbeaver.com/signin/).

2. Open the **Licenses** tab to view all your licenses.

    ![](images/license/tab.png)

3. Click the **Assignment** subtab to manage license end-users and track license usage.

    ![](images/license/tab-assign.png)

4. Select the license you need to reassign and press the icon in the right column.

5. In the pop-up window, enter the new license end user’s details:

    - Email  
    - First and last name  
    - Company  

    Then press **SAVE**. The license owner will be changed, and the license key (which contains the license end user’s
    name and company) will be updated.

    ![](images/license/reassign.png)

    > **Note**: When the license manager reassigns a license to another user, the license is completely recreated.  
    > The new user receives a new license, and the old license becomes invalid and is no longer visible in the customer’s account.

## Manage group licenses

If you have a group license, you can add users to it. To let another user manage the license, check **Allow User 1 to
manage license users**. This user becomes a **license manager** and can add or remove users.

> You can assign multiple license managers for the same group license. Each of them will be able to manage the list of  
> users independently.  

![](images/license/as-group.png)

The license stays in your account, but the assigned user’s email appears in the **End user** column on the
**Assignment** tab.

The new user will also see the license in their account and can [import it](How-to-Import-License#import-from-email).
They can’t change any license details.

If the new user doesn’t have an account yet, it’s created automatically.
They’ll get an email with a link to set a password, and the previous user will get an email that the license was removed.

### Import users from CSV  
  
You can also upload a list of end users for a group license using a CSV file. Use this method when you need to assign  
many users at once.  
  
To do this:  
  
1. Go to your **Assignment** tab  
2. Click **Import from CSV**  
3. Upload your `CSV` file containing the user details  
  
Each line in the CSV represents a user to be assigned to the group license.  
  
> **Example**:   
>  
> ```csv  
> alice@dbeaver.com;Alice Cooper  
> user-bob;Bob Bundy  
> ```  