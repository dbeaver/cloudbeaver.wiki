<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Google configuration](#google-configuration)
    - [Enabling Google authentication](#enabling-google-authentication)
    - [Configuring identity provider](#configuring-identity-provider)
    - [Configuring Google OAuth 2.0 application](#configuring-google-oauth-2.0-application)
    - [Testing Google authentication](#testing-google-authentication)
- [GCP configuration](#gcp-configuration)
    - [Enable GCP Services](#enable-gcp-services)
    - [Add custom scopes to the Google Identity Provider](#add-custom-scopes-to-the-google-identity-provider)
    - [Testing](#testing)
<!-- END doctoc -->

# Google configuration

### Enabling Google authentication

Go to the Administration menu and enable **Google** in the Server configuration tab.
<img width="1440" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/94b7844a-9e6c-4104-9a72-8bb09b5e6ca2">

### Configuring identity provider
1. Go to the Identity Providers tab and create a new configuration using the OpenID details.
<img width="1440" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/efe81901-63e1-441d-aa7b-eacaa6242157">

Client ID - Client ID from your Google OAuth 2.0 application

Client Secret - Client Secret from your Google OAuth 2.0 application

### Configuring Google OAuth 2.0 application
Open identity provider in CloudBeaver, copy `Redirect url`, and [set up redirect in Google application](https://developers.google.com/identity/openid-connect/openid-connect?hl=en#setredirecturi)

### Testing Google authentication

The new Federated tab becomes available after creating the configuration in the CloudBeaver authentication dialog. The user can select the configuration and thereafter login into the application using Google SSO.

<img width="722" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/a037215d-5d58-4f4a-bc5a-575f02157834">

# GCP configuration
In the CloudBeaver, it's possible to view and work with databases hosted in GCP, without the need to manually configure each connection to the database. To do this, you need to configure the integration of Google Identity provider with GCP.

### Enable GCP Services
Go to the Administration menu and enable **GCP** services in the Server configuration tab.
<img width="1439" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/b9906936-d9dd-413d-9c20-a1db63d3eb7e">

### Add custom scopes to the Google Identity Provider
* Go to the Identity Providers tab and open your existing Google provider.
* Enable `Add custom scopes` checkbox - this will allow you to specify additional scopes for your identity provider, and expand its capabilities
* Specify the following scopes:

```
https://www.googleapis.com/auth/spanner.admin;https://www.googleapis.com/auth/bigquery;https://www.googleapis.com/auth/cloud-platform;https://www.googleapis.com/auth/devstorage.full_control
```

| Scope | Description |
|-------------------------|------------------------------|
| https://www.googleapis.com/auth/spanner.admin | Allow to administrate Spanner databases |
| https://www.googleapis.com/auth/bigquery      | Allow to view and manage your data in Google BigQuery |
| https://www.googleapis.com/auth/cloud-platform| Gives access to the GCP and is needed to read a list of databases |
| https://www.googleapis.com/auth/devstorage.full_control  | Allow to manage BigQuery data |

<img width="1439" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/8f56204b-64fa-4b45-90b6-43bb53453e46">

### Testing
After setting up the provider, you need to re-login. Now you can open `Cloud connections` in the connection creation menu, if everything is configured correctly - you will see your project and databases in it
<img width="719" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/74403afe-ba12-4316-be9c-7d9cd63e1f61">