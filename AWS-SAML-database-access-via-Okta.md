<!-- frontmatter client=Web te_description="Configure AWS SAML authentication with Okta for secure database access in Team Edition. Set up federated SSO for your database connections." description="Configure AWS SAML authentication with Okta in CloudBeaver. Set up federated SSO for secure database access in your web-based environment." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
- [Configuration Steps](#configuration-steps)
<!-- END doctoc -->

CloudBeaver allows for database connections through AWS SAML with Okta authentication. This guide details the process
for establishing such connections. Please ensure you meet all the prerequisites outlined below before proceeding with
the configuration steps.

## Prerequisites

* **AWS IAM Configuration**: An active configuration of AWS IAM is necessary. This includes a properly set up AWS
  account with IAM Connect enabled. Additionally, ensure the account has the required permissions to create and
  manage identity providers and roles.
* **Okta setup**: Access an Okta account with the necessary permissions to configure applications.
* **CloudBeaver administrative access**: Ensure administrative privileges in CloudBeaver.

For this type of authentication, proxy access keys and secret keys are not required. This means there is no need to
generate static keys in AWS.

## Configuration Steps

1. **Log in to CloudBeaver as an Administrator**.

2. **Enable AWS services and AWS SAML provider**:

     * Navigate to **Settings -> Administration -> Server Configuration** and select the checkboxes for both **Cloud (AWS)** and **AWS SAML**.

    ![](images/authentication/aws_saml/Enable-Services.png)

3. **Create a blank Identity Provider**:

     * Go to **Settings -> Administration -> Identity Providers**.
     * Click on the **+ Add** button to create a draft of a new identity provider.
     * Initially, fill in only the necessary fields to generate the **Sign-in**/**Sign-out** URLs, **ACS** and **Entity ID**
       links. The remaining fields will be completed later.
     * After filling in the fields, click on the **Create** button to complete the blank identity provider configuration.

     > For instructions on configuring AWS Regions, see [AWS Settings](AWS-Settings#configure-aws-partitions-and-regions).

4. **Copy links**:
    1. Enter the newly created identity provider.
    2. Copy the **Sign in**, **Sign out**, **ACS** and **Entity ID** links.

        ![](images/authentication/aws_saml/Copy-links.png)

5. **Create SAML 2.0 application in Okta**:
    * Initiate the process by creating SAML 2.0 application in Okta. For detailed steps, consult
       the official [Okta documentation on application creation](https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_saml.htm).

    ![](images/authentication/aws_saml/Create-SAML-Application-in-Okta.png)

    * Under **Single Sign-on URL**, paste the copied from CloudBeaver application **Sign in** link.
    * Locate the **Audience URI (SP Entity ID)** and paste the **Entity ID** link.
    * In the same section, locate the **Show Advanced Settings** button and click to open additional settings.
        - Find **Other Requestable SSO URIs** and click the **Add Another +** button. Paste the **ACS** link and enter
          `0`
          in the **Index** field.
        - Insert `http://www.okta.com/${org.externalKey}` into the **SAML User ID** field. This is your provider ID
          value,
          which is automatically populated.
    * Click **Next** and then **Finish** to finalize these configurations.

    ![](images/authentication/aws_saml/SAML-configuration-in-Okta.png)

6. **Configure SAML settings in CloudBeaver**:
    1. Access **Settings -> Administration -> Identity Providers** in CloudBeaver.
    2. Click on the identity provider that was set up for SAML integration.
    3. **Retrieve SAML configuration URLs from Okta**:

        - In Okta, navigate to the **Sign On** settings of your SAML application.
        - Expand the **Hide details** section to view the necessary URLs.

    4. **Enter SAML details into CloudBeaver**:

        - Copy the **SSO sign-on URL**, **SSO sign-out URL**, and the **Issuer URL** from Okta.
        - Paste these URLs into the corresponding fields in CloudBeaver's identity provider settings.
        - Upload the **IDP x509 certificate**, which can be downloaded from Okta, into the respective field
          in CloudBeaver.
    5. **Complete additional fields**

        | Field Name                                  | Description                                                                                                         | 
        |---------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
        | **Description** (Optional)                  | Provide a brief description of the identity provider.                                                               |
        | **Icon URL** (Optional)                     | Enter the URL of an icon to represent this identity provider in CloudBeaver.                                   |
        | **User group mapping attribute** (Optional) | Specify the attribute that will be used for mapping user groups between CloudBeaver and the identity provider. |

    6. After entering all necessary information, save the settings to finalize the configuration of your SAML identity
     provider.

        ![](images/authentication/aws_saml/Configure-SAML-settings-in-CloudBeaver.png)

7. **Add users to application in Okta**:
   * In your newly created Okta application, assign people or groups. For detail steps, consult the
     official [Okta documentation on assign applications to users](https://help.okta.com/en-us/content/topics/users-groups-profiles/usgp-assign-apps.htm).

8. **Add Identity Provider in AWS IAM**:

   * Add a SAML identity provider in AWS IAM. This allows AWS to authenticate users managed by Okta. For comprehensive
     instructions, refer to the
     official [AWS documentation on identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_saml.html).

     ![](images/authentication/aws_saml/Add-Identity-Provider-in-AWS-IAM.png)

   > **Hint to obtain the Metadata document**:
   > 
   > - Navigate to Okta and select your application under **Applications**.
   > - Proceed to the **Sign On** tab, locate the **SAML 2.0** section, and click on the **Metadata URL**.
   > - Then, paste this URL into a new browser tab to open the XML content. Copy the XML content displayed in your browser
       into a new file.

9. **Configure a role for SAML 2.0 federation**:

   * The next step involves configuring an AWS role for SAML. This role will be used to grant permissions based on the
     authenticated identity from Okta. For a detailed walkthrough, visit the
     official [AWS documentation on creating roles for SAML 2.0 federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_saml.html).

     ![](images/authentication/aws_saml/Configure-a-role-for-SAML-federation.png)

   > **Hints for filling fields on the initial page when creating a role**:
   > 
   > - **Attribute**: You can choose `SAML:iss`.
   > - **Value**: To find Issuer, navigate to Okta and select your application under **Applications**. Then proceed to
       the **Sign On** tab, locate the **SAML 2.0** section, and there you will find the **Issuer URL** to copy.

10. **Configure SAML attributes in Okta for AWS**:

    To ensure proper session management and permissions during SAML authentication with AWS, configure the following SAML
    attributes in Okta:
    
    - Steps to Configure SAML Attributes:
      - Go to **Applications** in Okta, select your application, and edit the **SAML Settings** under **General**.
      - Scroll down to find the **SAML Settings** section and click **Edit** to modify the configurations.
      - After entering the edit mode, proceed to the **Configure SAML** section.
      - Locate and fill in the **Attribute statements (Optional)** settings.
    
      ![](images/authentication/aws_saml/Configure-SAML-attributes-in-Okta-for-AWS.png)

    | Attribute Name                                           | Name Format | Value Example                                                                          | Notes                                                   |
    |----------------------------------------------------------|-------------|----------------------------------------------------------------------------------------|---------------------------------------------------------|
    | `https://aws.amazon.com/SAML/Attributes/SessionDuration` | Basic       | `3600`                                                                                 | Set in seconds, range: 900 to 43200 seconds.            |
    | `https://aws.amazon.com/SAML/Attributes/Role`            | Basic       | `arn:aws:iam::123456789012:role/SAMLRole,arn:aws:iam::123456789012:saml-provider/Okta` | Format: `{roleArn},{identityProviderArn}`.              |
    | `https://aws.amazon.com/SAML/Attributes/RoleSessionName` | Basic       | `user.email`                                                                           | Use a unique identifier like `user.email` or `user.id`. |

    > **Note**: In the **Value** for the **Role** attribute, ensure the ARNs are correctly copied from AWS IAM.
    > The `roleArn` is the ARN for the role created for SAML integration, and `identityProviderArn` is the ARN for the
    > identity provider (Okta) configured in AWS IAM.
    
    > Set a default role and AWS session lifetime in the SAML configuration for consistent permissions, or customize via
    > attribute mapping for user-specific roles.
    > See [documentation](https://support.okta.com/help/s/article/How-to-define-and-configure-a-custom-SAML-attribute-statement?language=en_US)
    > for details.

11. Now you can log in through the newly created Federated authentication method in CloudBeaver, using the
   **Configuration name** you assigned during the setup.

12. **Verify the integration of AWS SAML and Okta**
    1. Once logged in, click on your username in CloudBeaver and navigate to the **User Info** tab.
    2. Here, you should see two AUTH tokens. Their presence indicates that the integration of AWS OpenID and Okta has been
       successfully completed, and CloudBeaver has access to the necessary credentials.

13. Following successful login, you can access the databases listed in [Cloud Explorer](Cloud-Explorer) that are
    integrated with your AWS account.