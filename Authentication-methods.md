### Overview

CloudBeaver provides various authentication methods, configurable by administrators. These settings can be accessed and
modified via **Settings -> Administration -> Server Configuration**, either during initial setup or at any later time.

### CloudBeaver Community Edition types of authentication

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

### CloudBeaver Enterprise Edition types of authentication

In addition to the authentication methods supported by the Community Edition (CE), CloudBeaver Enterprise Edition (EE)
offers a broader range of authentication options. For more detailed information on each method, please refer to the
subsequent sections.

![](images/authentication/enterprise-edition-authentication-methods.png)

#### AWS IAM access 
Amazon Web Services authentication allows users to authorize to CloudBeaver EE with IAM credentials. Once an IAM user is authorized to CloudBeaver instance, the appropriate user is created in the application with the User role by default (you can find more information about AWS IAM authentication at [AWS IAM](https://github.com/dbeaver/cloudbeaver/wiki/AWS-IAM) article).

_Note: Local and AWS accounts, used during the first configuration of CloudBeaver EE instance, become associated with the administrator who configured it. It means that the administrator can login to the application with the local and the IAM credentials and a new user will not be created after using these IAM credentials.

#### SAML access
SSO (Single Sign-On) authentication can be used for access to CloudBeaver EE. Once an SSO user is authorized to CloudBeaver instance, the appropriate user is created in the application with the User role by default (you can find more information about SSO authentication at [Single Sign On](https://github.com/dbeaver/cloudbeaver/wiki/Single-Sign-On) article).

#### AWS OpenId
#### Azure AD
#### Google
#### NTLM
#### Okta OpenId
#### OpenID

### CloudBeaver AWS
CloudBeaver Enterprise Edition for AWS supports AWS IAM and SAML authentication methods, but local and anonymous authentication are not available in it.

![2](https://user-images.githubusercontent.com/51405061/141135465-810ee95a-441a-431c-836e-f46f27dc8eb7.png)


