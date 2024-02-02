### Overview

CloudBeaver provides various authentication methods, configurable by administrators. These settings can be accessed and
modified via **Settings -> Administration -> Server Configuration**, either during initial setup or at any later time.

### CloudBeaver Community Edition authentication types

The Community Edition (CE) of CloudBeaver supports various types of authentication. Detailed information about each type
is available in the sections below.

![](images/authentication/comunity-edition-authentication-methods.png)

#### Anonymous access

This method allows users to interact with CloudBeaver without needing to authenticate. Further details can be found in
the [Anonymous access configuration](Anonymous-Access-Configuration) article.

#### Local access

Local access requires users to authenticate using a username and password. Administrators create user accounts and
assign roles to define user permissions. For more detailed information, see the [Local access authentication](Local-Access-Authentication) article.

#### Reverse poxy access

This authentication method is based on `HTTP` request headers. For more detailed information, see
the [Reverse Proxy Header Authentication](Reverse-proxy-header-authentication) article.

### CloudBeaver Enterprise Edition authentication types

In addition to the authentication methods supported by the Community Edition (CE), CloudBeaver Enterprise Edition (EE)
offers a broader range of authentication options. For more detailed information on each method, please refer to the
subsequent sections.

![](images/authentication/enterprise-edition-authentication-methods.png)

#### AWS IAM access 

AWS IAM authentication allows logging in with IAM credentials, automatically assigning a 'User' role in CloudBeaver. For
more details, see the [AWS IAM](AWS-IAM) article.

#### SAML access

SSO (Single Sign-On) authentication can be used for access to CloudBeaver EE. Once an SSO user is authorized to
CloudBeaver instance, the appropriate user is created in the application with the User role by default (you can find
more information about SSO authentication at [Single Sign On](Single-Sign-On) article).

#### OpenID

OpenID Connect (OIDC) authentication enables users to log in using credentials from an OpenID Connect identity provider,
simplifying the login process across different services. For further details, please consult
the [OpenID authentication](OpenID) article.

#### AWS OpenId

AWS OpenID Connect (OIDC) authentication integrates with AWS Identity and Access Management (IAM) to enable signing in
using an OpenID Connect identity provider. This approach allows for the secure delegation of permissions to AWS
resources based on the identity established by the provider. For more information, please refer to
the [AWS OpenID authentication](AWS-OpenID-Authentication.md) article.

#### Okta OpenId

Okta OpenID Connect (OIDC) authentication allows applications to authenticate users via Okta's OIDC provider. This
process enables secure and streamlined user access to applications and services without requiring them to manage
multiple passwords. For more information, refer to the [Okta OpenID Authentication](Okta-OpenID-Authentication.md) article.

#### Azure AD
#### Google
#### NTLM


### CloudBeaver AWS
CloudBeaver Enterprise Edition for AWS supports AWS IAM and SAML authentication methods, but local and anonymous authentication are not available in it.

![2](https://user-images.githubusercontent.com/51405061/141135465-810ee95a-441a-431c-836e-f46f27dc8eb7.png)


