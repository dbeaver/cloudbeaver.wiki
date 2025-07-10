<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Configuring a secret provider](#configuring-a-secret-provider)
  - [Add a secret provider](#add-a-secret-provider)
- [AWS secret provider settings](#aws-secret-provider-settings)
- [Vault secret provider settings](#vault-secret-provider-settings)
- [Authentication types](#authentication-types)
  - [Username/password authentication](#username/password-authentication)
  - [Token authentication](#token-authentication)
  - [JWT authentication](#jwt-authentication)
    - [Configuring JWT authentication](#configuring-jwt-authentication)
- [Creating a connection](#creating-a-connection)
<!-- END doctoc -->

### Overview 

CloudBeaver supports secret providers from [**AWS Secrets Manager**](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-net-applications-security/configure-asm.html) and [**HashiCorp Vault**](https://developer.hashicorp.com/vault/docs). Secrets can store any connection-related data, such as the host, port, and database name. 

Before configuring a secret provider in CloudBeaver, ensure that:

- **AWS Secrets Manager** or **HashiCorp Vault** is set up.
- You have the necessary access permissions.

> **Note**: If a secret is configured, it takes priority over other authentication settings.

### Configuring a secret provider

Before setting up a secret provider, you need to enable secret management:

1. Go to **Settings -> Administration -> Server Configuration**.
2. In the **Configuration** section, select **Enable Secret Management**.
3. Click **Save**.

After enabling secret management, a **Secret Management** tab appears. You can now add a provider.

#### Add a secret provider

1. Open **Secret Management** tab.
2. Click **+ Add**.
3. Select a provider from the dropdown menu.

### AWS secret provider settings

1. Fill in the required fields.

    ![](images/network/configuring-secret-provider.png)

    | Field                  | Description                                                                                                                             |
    |------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
    | **ID**                 | Enter a unique identifier for the configuration.                                                                                        |
    | **Configuration name** | Enter a descriptive name for this configuration.                                                                                        |
    | **Description**        | Provide a brief description of this secret provider configuration.                                                                      |
    | **CloudId**            | AWS configuration settings. For more details on configuring AWS Cloud in CloudBeaver, see [AWS Cloud Explorer](Cloud-Explorer). |
    | **Region**             | AWS region where secrets are stored.                                                                                                    |

2. Click **Create** to save the configuration.

### Vault secret provider settings

1. Fill in the required fields.

    ![](images/network/configuring-vault-secret-provider.png)

    | Field                   | Description                                                                                   |
    |-------------------------|-----------------------------------------------------------------------------------------------|
    | **ID**                  | Enter a unique identifier for the configuration.                                              |
    | **Configuration name**  | Enter a descriptive name for this configuration.                                              |
    | **Description**         | Provide a brief description of this secret provider.                                          |
    | **Authentication Type** | Select an [authentication type](#authentication-types) (`TOKEN`, `JWT`, `USERNAME_PASSWORD`). |

    > **Note**: When using `USERNAME_PASSWORD` or `TOKEN` authentication, all users will have the same level of access to
    > all secrets. If you need access control with different permissions for users, use `JWT` authentication.

2. Click **Create** to save the configuration.

### Authentication types

#### Username/password authentication

Use a username and password to authenticate with the Vault server.

| Field        | Description                  |
|--------------|------------------------------|
| **Username** | Username for authentication. |
| **Password** | Password for authentication. |

#### Token authentication

Use an authentication token to access the Vault server.

| Field     | Description                                                |
|-----------|------------------------------------------------------------|
| **Token** | Authentication token required to access the Vault server.  |

#### JWT authentication

Use a JSON Web Token (JWT) for authentication.

| Field                      | Description                                                                                                                                        |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Vault server URL**       | URL of the Vault server used to retrieve secrets.                                                                                                  |
| **Vault JWT Provider ID**  | Identifier for the JWT provider created on the Vault side (`Auth Method` in Vault).                                                                |
| **Vault Role Claim**       | The value of the role name in the JWT token where the custom role is stored. See the [configuration steps](#configuring-jwt-authentication) below. |

##### Configuring JWT authentication

JWT authentication requires an external **Single Sign-On (SSO) provider** (e.g., [Okta](Okta-OpenID-Authentication))  
because Vault does not generate JWTs internally. It works with any **OpenID Connect (OIDC) provider** that issues JWT tokens. 

This configuration happens on the Vault side and includes setting up authentication methods, validation rules, and role
mappings.

> **Note**: You must be logged into CloudBeaver with the same authentication provider that Vault is configured with. For
> instance, if Vault is set up with Okta, you must log in through Okta-logging in through a different provider, like
> Google, will not work.

1. **Enable the JWT authentication method in Vault**.

    - Enable JWT authentication.
    - Configure JWT validation settings, such as issuer and audience.

2. **Create a role in Vault**.

    - Vault does not assign roles automatically.
    - Use the [API](https://developer.hashicorp.com/vault/api-docs/auth/jwt#create-update-role) to create a role.
    - Define policies and specify claims for user identification.

    a. **Configure role assignment in the SSO provider**.
   
      - Ensure your SSO provider includes user roles in the JWT.
      
      > Use the SSO provider’s documentation to configure role claims.

    b. **Match the Vault Role Claim with a JWT claim**.
   
      - The **Vault Role Claim** field should match the custom claim in the JWT token.
      - If it does not match, authentication will fail.

> See the [Vault documentation](https://developer.hashicorp.com/vault/docs/auth/jwt) for more details.

### Creating a connection  

1. Start [creating a connection](Create-Connection)
2. In the **Create Connection** wizard, go to the **Main** tab, choose a secret provider configuration and enter the
   secret name in the **Settings** field.

   > The secret name must match the name stored in **AWS Secrets Manager** or **HashiCorp Vault**:
   > 
   > - For **Vault**, use the following format `secret/your_secret_name`.
   > - For **AWS**, use `your_secret_name`.

3. If the secret doesn’t include all required details (such as the `host` or `port`), enter them manually in the
   connection settings.
4. Click the **Test** button to verify your settings. If configured correctly, CloudBeaver will
   establish a connection using the **Secret Provider**. 
5. Click **Create** to save the connection.