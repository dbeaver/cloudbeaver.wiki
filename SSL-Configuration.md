<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Setting up SSL configuration](#setting-up-ssl-configuration)
- [Setting up SSL configuration via Driver properties](#setting-up-ssl-configuration-via-driver-properties)
- [Import SSL certificates on startup](#import-ssl-certificates-on-startup)
<!-- END doctoc -->


### Overview

CloudBeaver supports the ability to establish connections using Secure Socket Layer (SSL), a protocol for creating authenticated and encrypted links between networked computers.

> **Note**: SSL parameters are optional and should only be specified if required by your server configuration.

### Setting up SSL configuration

1. Start by [creating a connection](Create-Connection).
2. Go to the **SSL** tab in the connection settings.
3. Enable the checkbox **Enable SSL**
4. Configure the required settings:

| Parameter                                    | Description                                            |
|----------------------------------------------|--------------------------------------------------------|
| **CA Certificate**                           | Path to the Certificate Authority (CA) certificate.    |
| **Client Certificate**                       | Path to the client's public key certificate.           |
| **Client Private Key**                       | Path to the client's private key.                      |
| **SSL Mode**                                 | Desired security level for SSL.                        |
| **SSL Factory**                              | Provide SSLSocketFactory factory class name.           |
| **Cipher Suites (optional)**                 | Specify a comma-separated cipher suites list to use.   |
| **Skip host name validation**                | Whether to bypass hostname validation.                 |
| **Use self signed certificate (non-secure)** | Acceptance of self-signed certificates.                |
| **Force TLS 1.2**                            | Enforce using TLS version 1.2.                         |
| **Verify server certificate**                | Ensures the server certificate is valid.               |
| **Allow public key retrieval**               | Allows the retrieval of the server's public key.       |

> **Note**: The availability of these parameters can vary depending on the database.

5. If all other necessary connection settings are configured, complete the setup by clicking **Finish**, or test the
   configuration by clicking **Test Connection** to ensure that SSL is functioning correctly.

> **Tip:** To avoid entering credentials every time, enable the **Save credentials for the current user** option.
> Depending on the connection type, the checkbox name may vary. For more details,
> see [Credential saving options](Create-Connection#credential-saving-options).

### Setting up SSL configuration via Driver properties

For some databases, an alternative method to configure SSL settings is available through the **Driver properties** tab.
This approach allows access to additional or driver-specific SSL options that may not be present in the main SSL tab:

1. Select the **Driver properties** tab within the **Connection settings**.

   ![](images/network/ssl/ssl-driver-properties-configuration.png)

2. Look for properties prefixed with `ssl`, such as `sslResponseTimeout`, `sslfactoryarg`, `sslhostnameverifier`, etc.
   Configure the necessary properties according to your database and server requirements.

3. If all other necessary connection settings are configured, complete the setup by clicking **Finish**, or test the
   configuration by clicking **Test Connection** to ensure that SSL is functioning correctly.

### Import SSL certificates on startup

CloudBeaver can import certificates from a predefined folder at startup. This method is useful for databases protected by self-signed certificates. It ensures secure connections without manual setup, especially when a firewall or internal security policies require specific certificates.

To add a certificate, place the file in the `{workspace}/.data/custom-certs` folder on the server.
CloudBeaver will detect and import it on startup. 

> For more details on `workspace` location, see [Workspace location](Workspace-Location)

To manually copy a certificate, use the following command from the Compose project directory:

```sh
docker compose cp /path/to/cacert/root.chain.pem cloudbeaver:/opt/cloudbeaver/workspace/.data/custom/
```
After copying the certificate, restart the cluster (if it is already running) to apply the changes:

```sh
docker compose restart
```

Read more about [CloudBeaver deployment](CloudBeaver-Deployment).


For more details on configuration, see [Server configuration](Server-configuration#main-server-configuration).

> **Note**: Only certificates are imported, not private keys.