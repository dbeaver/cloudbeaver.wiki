<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Authentication](#authentication)
  - [Brute force protection](#brute-force-protection)
- [Access management](#access-management)
- [Connection network options](#connection-network-options)
- [Network and security settings](#network-and-security-settings)
- [Additional security options](#additional-security-options)
<!-- END doctoc -->


In CloudBeaver, you can manage security and access on several levels.  
These settings let you control how users sign in, who can access the system, how database connections are secured, and
how the server is protected on the network.

You can configure:

- **Authentication** - sign-in methods for users
- **Access management** - permissions and policies for accounts and teams
- **Connection network options** - encryption and tunnels for database connections
- **Network and security settings** - domains, proxies, certificates, and secure storage
- **Additional security options** - password recovery, credentials storage, provisioning, and restrictions

## Authentication

Configure how users sign in. Choose local accounts, enterprise identity providers, or cloud-specific services.

- [Anonymous access](Anonymous-Access-Configuration)
- [Local authentication](Local-Access-Authentication)
- [LDAP](LDAP-Authentication)
- [SAML](SAML)
- [OpenID](OpenID)
- [NTLM](NTLM-User-Authentication)
- [JWT](JWT-authentication)
- [AWS IAM](AWS-IAM)
- [Microsoft Entra ID](Microsoft-Entra-ID-authentication), and others

> See [Authentication methods](Authentication-methods) for a full overview.

### Brute force protection

CloudBeaver can protect against brute force attacks on both application login and database connections.

- **Login protection** - block users after several failed login attempts  
- **Connection protection** - temporarily block the ability to connect after repeated failed attempts (for example, wrong database password)

> For more details, see [Password policy](Password-policy)

## Access management

Control who can sign in and what they can do. Enforce password rules, assign permissions, and organize users into teams.

- [Users](Users) and [Teams](Teams)
- [Password policy](Password-policy)

## Connection network options

Secure database connections at the connection level. Enable SSL, set up SSH tunnels, and manage keys.

- [SSL configuration](SSL-Configuration) - encrypt traffic with CA-signed or self-signed certificates  
- [SSH configuration](SSH-Configuration) - protect connections with SSH tunnels and key authentication

## Network and security settings

Manage how the server is exposed on the network. Configure domains, proxies, TLS, and secure storage for sensitive data.

| Setting                      | Description                                                                                                                  | Reference                                                             |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| **Domain manager**           | Configure a custom domain, and apply SSL certificates                                                                        | [Domain manager](Domain-Manager)                                   |
| **Reverse proxy**            | Control and filter incoming traffic, enable auth via headers, offload TLS, enforce HTTPS, and configure multiple server URLs | [Proxy configuration](Proxy-Configuration)                         |
| **Secret management**        | Store and retrieve credentials from providers like AWS Secrets or Vault                                                      | [Secret providers](Secret-Providers)                               |
| **Java security properties** | Override default JVM crypto properties for compliance and security policies                                                  | [Java security properties](How-to-change-Java-security-properties) |

## Additional security options

CloudBeaver also provides extra security features that complement authentication, access control, and connection
settings.

| Setting                         | Description                                                     | Reference                                                                     |
|---------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Password recovery**           | Restore access if the main password is lost                     | [Admin password recovery](Admin-Password-Recovery)                         |
| **User credentials storage**    | Control how saved credentials are stored and protected          | [User credentials storage](User-credentials-storage)                       |
| **Pre-configured permissions**  | Define default permissions for new database connections         | [Pre-configured permissions](Pre-configured-permissions-for-connections)   |
| **User provisioning**           | Automate account creation and updates with provisioning systems | [Provisioning users](Administration-Users-Provisioning)                    |
| **Proxy header authentication** | Authenticate users via trusted reverse proxy headers            | [Reverse proxy header authentication](Reverse-proxy-header-authentication) |