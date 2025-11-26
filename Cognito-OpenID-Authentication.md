<!-- frontmatter client=Web description="Configure AWS Cognito OpenID authentication in CloudBeaver. Set up secure user authentication for your web-based database management." -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Configuration steps](#configuration-steps)
  - [Step 1: Enabling Cognito OpenID Authentication](#step-1--enabling-cognito-openid-authentication)
  - [Step 2: Adding an Identity Provider](#step-2--adding-an-identity-provider)
  - [Step 3: Logging in](#step-3--logging-in)
<!-- END doctoc -->

Cognito OpenID Authentication provides a robust solution for managing user authentication and access in applications. By
integrating with Amazon Cognito, it utilizes the OpenID Connect protocol to offer a secure and scalable user management
system. This method simplifies the authentication process. For detailed instructions on setting up Cognito OpenID, it is
advisable to consult the [official Amazon Cognito documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-oidc-idp.html).

## Configuration steps

### Step 1: Enabling Cognito OpenID Authentication

1. As an administrator, go to **Settings -> Server Configuration**.

2. Find the **AWS** option (in the Configuration section) and **Cognito OpenID** (in the Authentication Settings section).
   Activate this setting to enable Cognito OpenID authentication.

    ![](images/authentication/cognito_openid/cognito-openid-enable.png)

3. Save the changes.

### Step 2: Adding an Identity Provider

1. As an administrator, navigate to **Settings -> Identity Providers**.

2. Click on the **+ Add** button.

3. Fill in the following fields:

    ![](images/authentication/cognito_openid/cognito-openid-identity-provider.png)

   | Field                         | Description                                                                                  |
   |-------------------------------|----------------------------------------------------------------------------------------------|
   | **Provider**                  | Select `Cognito OpenID` from the dropdown menu.                                              |
   | **ID**                        | Enter a unique identifier for the configuration.                                             |
   | **Configuration name**        | Enter a descriptive name for this configuration.                                             |
   | **Description**               | Provide a brief description of this identity provider configuration.                         |
   | **Icon URL**                  | Enter the URL of an icon to represent this provider.                                         |
   | **Disabled**                  | Leave unchecked to enable this identity provider.                                            |
   | **Client ID**                 | The client identifier provided by the OpenID Connect provider.                               |
   | **Client Secret**             | A secret key associated with the client ID for authentication.                               |
   | **IDP auth endpoint URL**     | The endpoint for initiating the authentication process.                                      |
   | **IDP token endpoint URL**    | The endpoint for obtaining access and refresh tokens.                                        |
   | **IDP userinfo endpoint URL** | Fill in with the endpoint URL found in the Amazon Cognito User Pool under "App integration". |
   | **Region**                    | Specify the AWS region of your Cognito User Pool.                                            |
   | **Identity pool ID**          | Enter the ID of your Cognito Identity Pool.                                                  |
   | **Custom role ARN**           | Provide ARN of the role that will be used by the users during authorization.                 |

4. Click on the **Create** button.

5. **Copy Redirect and Sign out Links**:
   1. Enter the newly created identity provider.
   2. Copy the **Redirect** link and the **Sign out** link.

6. **Update Redirect URIs in Amazon Cognito**.

### Step 3: Logging in

1. With the Cognito OpenID configuration now established, proceed to the login screen.

2. Select the Federated authentication method, labeled with the **Configuration name** you specified.

    ![](images/authentication/cognito_openid/cognito-openid-federated-method-authentication.png)

3. Clicking on this authentication method will redirect you to the **Sign in with Google** page.

4. After selecting the necessary account, you will be automatically redirected and logged into the CloudBeaver.