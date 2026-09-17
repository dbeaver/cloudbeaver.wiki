<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Turn on secret management](#turn-on-secret-management)
- [Add a secret provider](#add-a-secret-provider)
  - [AWS secrets](#aws-secrets)
  - [AWS Integrated Cloud Secrets](#aws-integrated-cloud-secrets)
  - [Azure Key Vault](#azure-key-vault)
  - [Google Cloud Secret Manager](#google-cloud-secret-manager)
  - [Vault secrets](#vault-secrets)
    - [Authentication types](#authentication-types)
      - [Username/password authentication](#username/password-authentication)
      - [Token authentication](#token-authentication)
      - [JWT authentication](#jwt-authentication)
      - [Configuring JWT authentication](#configuring-jwt-authentication)
  - [CyberArk](#cyberark)
<!-- END doctoc -->

Before adding a secret provider in CloudBeaver, make sure:

- The provider is set up and accessible.
- You have the required permissions.
- Secret management is enabled in the server configuration.

> See [step-by-step example](Secret-Provider-Setup-Example) for creating and using a secret.

## Turn on secret management

1. Sign in as an administrator and go to **Settings -> Administration -> Server Configuration**.
2. In the **Configuration** section, enable **Secret Management**.
3. Click **Save**.

Once enabled, a new **Secret Management** tab appears in the interface.

## Add a secret provider

1. Open the **Secret Management** tab.
2. Click **+ Add**.
3. Choose a provider from the dropdown list.

### AWS secrets

1. Fill in the required fields.

    ![](images/network/configuring-secret-provider.png)

    | Field                      | Description                                                        |
    |----------------------------|--------------------------------------------------------------------|
    | **ID**                     | Enter a unique identifier for the configuration.                   |
    | **Configuration name**     | Enter a descriptive name for this configuration.                   |
    | **Description** (Optional) | Provide a brief description of this secret provider configuration. |
    | **Region**                 | AWS region where the secrets are stored.                           |
    | **Credentials**            | Method used to authenticate with AWS.                              |

2. Click **Create** to save the configuration.

### AWS Integrated Cloud Secrets

1. Fill in the required fields.

    ![](images/network/configuring-integrated-aws-secret-provider.png)

    | Field                      | Description                                                                                                                    |
    |----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
    | **ID**                     | Enter a unique identifier for the configuration.                                                                               |
    | **Configuration name**     | Enter a descriptive name for this configuration.                                                                               |
    | **Description** (Optional) | Provide a brief description of this secret provider configuration.                                                             |
    | **Region**                 | AWS region where secrets are stored.                                                                                           |
    | **CloudId**                | AWS configuration settings. This field populates automatically if you have configured the [Cloud Explorer](Cloud-Explorer). |

### Azure Key Vault

<!-- version 26.2 -->

1. Fill in the required fields.

    ![](images/network/configuring-azure-key-vault-provider.png)

    | Field                              | Description                                                                                                                                                                                    |
    |------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **ID**                             | Enter a unique identifier for the configuration                                                                                                                                                |
    | **Configuration name**             | Enter a descriptive name for this configuration                                                                                                                                                |
    | **Description** (Optional)         | Provide a brief description of this secret provider configuration                                                                                                                              |
    | **Key Vault name**                 | Name of the Azure Key Vault that stores the secrets                                                                                                                                            |
    | **Credentials**                    | Type used to authenticate with Azure. <br><br>Available authentication types:<br>- **Default credentials**<br>- **Session credentials**<br>- **Client certificate**<br>- **Cloud integration** |

2. Click **Create** to save the configuration.

> **Tip**: When **Credentials** is set to `Cloud Integration`, the **Cloud ID** field appears. It’s populated
> automatically if you have configured the [Cloud Explorer](Cloud-Explorer).

### Google Cloud Secret Manager

1. Fill in the required fields.

    ![](images/network/configuring-gcp-secret-provider.png)

    | Field                      | Description                                                                                                                    |
    |----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
    | **ID**                     | Enter a unique identifier for the configuration.                                                                               |
    | **Configuration name**     | Enter a descriptive name for this configuration.                                                                               |
    | **Description** (Optional) | Provide a brief description of this secret provider configuration.                                                             |
    | **Project**                | Google Cloud project ID where the secrets are stored.                                                                          |
    | **Credentials**            | Method used to authenticate with Google Cloud.                                                                                 |

    > **Tip**: When **Credentials** is set to `Cloud Integration`, the **Cloud ID** field appears. It’s populated
    > automatically if you have configured the [Cloud Explorer](Cloud-Explorer).

2. Click **Create** to save the configuration.

### Vault secrets

1. Fill in the required fields.

    ![](images/network/configuring-vault-secret-provider.png)

    | Field                       | Description                                                                                   |
    |-----------------------------|-----------------------------------------------------------------------------------------------|
    | **ID**                      | Enter a unique identifier for the configuration.                                              |
    | **Configuration name**      | Enter a descriptive name for this configuration.                                              |
    | **Description** (Optional)  | Provide a brief description of this secret provider.                                          |
    | **Authentication Type**     | Select an [authentication type](#authentication-types) (`TOKEN`, `JWT`, `USERNAME_PASSWORD`). |

    > **Note**: When using `USERNAME_PASSWORD` or `TOKEN` authentication, all users will have the same level of access to
    > all secrets. If you need access control with different permissions for users, use `JWT` authentication.

2. Click **Create** to save the configuration.

#### Authentication types

##### Username/password authentication

Use a username and password to authenticate with the Vault server.

| Field        | Description                  |
|--------------|------------------------------|
| **Username** | Username for authentication. |
| **Password** | Password for authentication. |

##### Token authentication

Use an authentication token to access the Vault server.

| Field     | Description                                                |
|-----------|------------------------------------------------------------|
| **Token** | Authentication token required to access the Vault server.  |

##### JWT authentication

Use a JSON Web Token (JWT) for authentication.

| Field                      | Description                                                                                                                                        |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Vault server URL**       | URL of the Vault server used to retrieve secrets.                                                                                                  |
| **Vault JWT Provider ID**  | Identifier for the JWT provider created on the Vault side (`Auth Method` in Vault).                                                                |
| **Vault Role Claim**       | The value of the role name in the JWT token where the custom role is stored. See the [configuration steps](#configuring-jwt-authentication) below. |

##### Configuring JWT authentication

JWT authentication requires an external **Single Sign-On (SSO) provider** (e.g., [Okta](Okta-OpenID-Authentication))
because Vault does not generate JWTs internally. It works with any **OpenID Connect (OIDC) provider** that issues JWT
tokens.

This configuration happens on the Vault side and includes setting up authentication methods, validation rules, and role
mappings.

> **Note**: You must be logged into CloudBeaver with the same authentication provider that Vault is configured with. For
> instance, if Vault is set up with Okta, you must log in through Okta - logging in through a different provider, like
> Google, will not work.

1. **Enable the JWT authentication method in Vault**

    - Enable JWT authentication.
    - Configure JWT validation settings, such as issuer and audience.

2. **Create a role in Vault**

    - Vault does not assign roles automatically.
    - Use the [API](https://developer.hashicorp.com/vault/api-docs/auth/jwt#create-update-role) to create a role.
    - Define policies and specify claims for user identification.

    a. **Configure role assignment in the SSO provider**
   
      - Ensure your SSO provider includes user roles in the JWT.
      
      > Use the SSO provider's documentation to configure role claims.

    b. **Match the Vault Role Claim with a JWT claim**
   
      - The **Vault Role Claim** field should match the custom claim in the JWT token.
      - If it does not match, authentication will fail.

> See the [Vault documentation](https://developer.hashicorp.com/vault/docs/auth/jwt) for more details.

### CyberArk

1. Fill in the required fields.

    ![](images/network/configuring-cyberarc-provider.png)

    | Field                                         | Description                                                                                                                                                                                    |
    |-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **ID**                                        | Enter a unique identifier for the configuration.                                                                                                                                               |
    | **Configuration name**                        | Unique identifier for the secret configuration in CloudBeaver.                                                                                                                            |
    | **Description** (Optional)                    | Provide a brief description of this secret provider.                                                                                                                                           |
    | **Server URL**                                | URL of the Conjur OSS server (e.g., `https://conjur.example.com`).                                                                                                                             |
    | **Account**                                   | Conjur tenant or organization account name (e.g., `myorg`).                                                                                                                                    |
    | **Login**                                     | Conjur user ID used for authentication.                                                                                                                                                        |
    | **API Key**                                   | API key associated with the Conjur user for `authn` login.                                                                                                                                     |
    | **Policy branch**                             | Path to the policy namespace where secrets are stored (e.g., `dev/app`).                                                                                                                       |
    | **Trust CyberArk SSL Certificate** (Optional) | Trust the CyberArk server's SSL certificate without manual import. Enable this if you're using a self-signed certificate or connecting to a server whose certificate isn't trusted by default. |

     > For more details on authentication, policy structure, and SSL configuration, CyberArk official documentation.

2. Click **Create** to save the configuration.