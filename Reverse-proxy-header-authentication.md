### Overview

CloudBeaver offers a feature for authorization and authentication using reverse proxy headers. This method allows to
authenticate users via specific HTTP header fields.

### Configuration Steps

#### Step 1: Enabling Reverse proxy authentication

1. As an administrator, navigate to the **Settings -> Server configuration**.

2. Locate the **Reverse proxy** option and activate this setting to allow reverse proxy authentication.

    ![](images/authentication/reverse_proxy/reverse-proxy-authentication-overview.png)

3. Save changes.

#### Step 2.1: Reverse proxy identity provider configuration in Community Edition
Add `app.authConfigurations` to `.cloudbeaver.runtime.conf` (in Community edition). 

Obligatory fields: id, provider, displayName. Please, do not change provider name, it must be specified as reverseProxy.

You can configure HTTP headers in parameters.

```
  "app": {
    ...
    "authConfigurations": [
      {
        "id": "your_proxy_id",
        "provider": "reverseProxy",
        "displayName": "your_proxy_username",
        "disabled": true,
        "iconURL": "",
        "description": "",
        "parameters": {
          "logout-url": "https://link_if_needed",
          "user-header": "",
          "team-header": "",
          "first-name-header": "",
          "last-name-header": ""
        }
      }
    ]
  }
```
#### Step 2.2: Reverse proxy identity provider configuration in [Enterprise](CloudBeaver-EE-Overview) and [Team](Getting-started-with-Team-Edition)
In PRO versions reverse proxy could be configured via GUI.

1. As an administrator, navigate to the **Settings -> Server configuration**.
2. Press **Add**.
3. Select Reverse Proxy in the **Provider** dropdown.
4. Fill in the fields ID and Configuration name.
5. Press **Save**.

![reverse proxy provider creation](https://github.com/dbeaver/cloudbeaver/assets/139753579/044d05fe-00ba-4ccc-8102-f41a51c07729)


#### Step 3: Configuring default HTTP header fields

Configure the standard HTTP header fields as follows:

1. **Header User Name**: Set as `X-User`.
2. **Header Team Name**: Use `X-Role`.
3. **Header User First Name**: Designate as `X-First-name`.
4. **Header User Last Name**: Set as `X-Last-name`.

#### Header example

Consider a user named `newuser`, belonging to both `user` and `admin` teams. To access an application with reverse proxy
header authentication enabled, the following HTTP headers should be set in the request to the CloudBeaver application:

```
X-User: newuser
X-Role: user|admin
X-First-name: [Your First Name]
X-Last-name: [Your Last Name]
```

> **Tip**: CloudBeaver categorizes users into two default teams: `user` and `admin`. The delimiter used to separate
> teams in the header is `|`.