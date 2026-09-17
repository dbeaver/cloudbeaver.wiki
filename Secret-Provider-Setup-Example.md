<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Enable KV secrets engine](#enable-kv-secrets-engine)
- [Create a secret](#create-a-secret)
- [Create a connection](#create-a-connection)
<!-- END doctoc -->

This guide shows a basic setup for a secret provider using the web UI. The example uses HashiCorp Vault, but the same
approach applies to other providers.

## Enable KV secrets engine

1. Open the Vault UI.
2. Go to **Secrets Engines**.
3. Click **Enable new engine +**.
4. Select **KV**, set **Path** to `secret`, and click **Enable Engine**.

    ![](images/secret-manager/enable-secret-engine.png)

> **Tip**: If KV is already enabled, reuse the existing mount path.

## Create a secret

1. Go to **Secrets Engines -> secret**.
2. Click **Create secret +**.
3. Enter name.
4. Add key-value pairs.

    ![](images/secret-manager/secret-key-value-pairs.png)

5. Click **Save**.

## Create a connection

1. Start [creating a connection](Create-Connection).
2. In the **Create Connection** wizard, go to the **Main** tab, choose a **Configuration Name** and enter the
   **Secret Name** in the **Secret Parameters** section.

    ![](images/secret-manager/secret-provider-configuration-in-connection.png)

    > **Note**: Secret name format depends on the provider. See [Secret name format](Secret-Requirements#secret-name-format).

3. If required fields are missing in the secret, enter them manually.
4. Click **Test** to verify your settings.
5. Click **Create** to save the connection.