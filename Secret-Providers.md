<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Supported providers](#supported-providers)
<!-- END doctoc -->

CloudBeaver supports external secret managers to store connection credentials outside the application.

Instead of entering connection details manually, you store them in your secret provider and reference the secret by
name when creating a connection. CloudBeaver retrieves the values at runtime and applies them automatically.

Typical workflow:

1. Create a secret in your external provider - see [Secret requirements](Secret-Requirements) for field requirements.
2. Configure a secret provider in CloudBeaver - see [Set up secret providers](Configure-Secret-Providers).
3. Create a connection and enter the secret name.

> **Tip**: See [step-by-step example](Secret-Provider-Setup-Example) for creating and using a secret.

## Supported providers

| Secret manager                          | Description                                                                                                  | Documentation                                                                                                                            |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **AWS Secrets Manager**                 | Managed service from AWS for storing and retrieving secrets securely. Requires IAM permissions.              | [AWS documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-net-applications-security/configure-asm.html) |
| **AWS Systems Manager Parameter Store** | AWS service for storing configuration data and secrets. Integrates with IAM and supports encryption via KMS. | [AWS documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)                   |
| **Azure Key Vault**                     | Managed Azure service for storing and accessing secrets. Uses Microsoft Entra ID for access control.         | [Microsoft documentation](https://learn.microsoft.com/azure/key-vault/)                                                                  |
| **HashiCorp Vault**                     | Open-source tool for managing secrets and protecting sensitive data. Supports fine-grained access control.   | [HashiCorp documentation](https://developer.hashicorp.com/vault/docs)                                                                    |
| **CyberArk**                            | Enterprise-grade security platform designed for managing privileged access and secrets.                      | [CyberArk documentation](https://www.cyberark.com/)                                                                                      |
| **Google Cloud Secret Manager**         | Managed service from Google Cloud for storing and accessing secrets. Uses IAM for access control.            | [Google Cloud documentation](https://cloud.google.com/secret-manager/docs)                                                               |