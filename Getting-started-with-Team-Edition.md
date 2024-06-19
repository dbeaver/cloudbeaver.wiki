<!-- META products: [TE] -->
<!-- START doctoc -->
#### Table of contents
- [Step 1. Server deployment](#step-1.-server-deployment)
- [Step 2. Initial server setup](#step-2.-initial-server-setup)
- [Step 3. Download and use the desktop client (optional)](#step-3.-download-and-use-the-desktop-client-(optional))
<!-- END doctoc -->


**Team Edition** is the most comprehensive DBeaver product for effective team collaboration which consists of three parts:

1. **DBeaver Team Edition server** that handles authentication, provisions projects and enables collaboration features

2. **DBeaver Team Edition web** client which is based on CloudBeaver Enterprise

3. **DBeaver Team Edition desktop** client which is based on DBeaver Ultimate.

To start working with Team Edition, go through the following steps:

### Step 1. Server deployment

The server part consists of several docker containers.
We offer instructions for the two most common orchestration technologies: Docker Compose and Kubernetes.
You can find these instructions [in our public git repository](https://github.com/dbeaver/team-edition-deploy/).
If these instructions don't suit your environment or if you need any other help,
please don't hesitate to contact our [technical support](https://dbeaver.com/support/).

### Step 2. Initial server setup

[Initial server setup](TE-Server-Configuration)

### Step 3. Download and use the desktop client (optional)

You can download DBeaver Team client from https://dbeaver.com/download/team-edition/.

After installation, you need to configure desktop client to connect to your previously deployed server.

By default, the client will try to detect server automatically by getting value from:
- Environment variable `DBEAVER_DOMAIN_CONTROLLER`
- Init parameter `DBEAVER_DOMAIN_CONTROLLER` (it can be set in dbeaver.ini file by adding line `-DDBEAVER_DOMAIN_CONTROLLER=URL` at the end
- Windows registry key `HKEY_CURRENT_USER\Software\DBeaverTeam\DomainControllerURL`
- Windows registry key `HKEY_LOCAL_MACHINE\Software\DBeaverTeam\DomainControllerURL`

If none of these methods succeed (default behavior) then it will ask for DC URL in popup dialog.
After that passed URL will be saved in file `%APPDATA%\DBeaverData\team-workspace\.metadata\domain-controller.properties`. 
You can change saved value in this file manually later.