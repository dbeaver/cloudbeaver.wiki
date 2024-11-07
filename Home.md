<!-- META products: [CE, EE, AWS] -->
<!-- DOCTOC SKIP -->

# About CloudBeaver

CloudBeaver is a lightweight web application designed for comprehensive data management. It allows you to work with
various data sources, including SQL, NoSQL, and cloud databases, all through a single secure cloud solution accessible
via a browser.

<div align="center"><img src="images/cloudbeaver-head.png" width="300"/></div>

> **Tip:** For a practical demonstration of CloudBeaver's capabilities, please refer to our demo server. For more
> information, see [Demo Server](Demo-Server).

## Multiple Database Support and Drivers Management

- **Database Support** Interact with different databases through a unified
  interface. [Learn more](https://dbeaver.com/docs/cloudbeaver/Supported-databases/)
- **Drivers' Management** Create custom drivers and edit existing ones. [Learn more](Drivers-Management) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Secure Connectivity and Authentication

- **Centralized Access** Facilitate a centralized access management
  system. [Learn more](Administration-Users-Provisioning) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- **Connection Access Management** Harness administrator privileges to manage user access for shared
  connections. [Learn more](Create-Connection#connection-access-management)

## Data and SQL Management

- **Data Management** Use flexible data filters and switch between views for interactive data
  handling. [Learn more](Data-editor)
- **SQL Development Tools** Enhance your SQL development with autocomplete and syntax
  highlighting. [Learn more](SQL-Editor)
- **Script Execution** Execute and manage scripts efficiently. [Learn more](SQL-Editor#script-execution)
- **Data Export** Easily export your data to various formats. [Learn more](Data-export)
- **Data Import** Import files into your database with ease. [Learn more](Data-import)
- **Data Types** Manage and display diverse data types.

## Entity Relationship Diagrams and Visual Query Builder

- **ER Diagrams** Visualize database schemas and relationships. [Learn more](Entity-Diagrams) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- **Visual Query Builder** Construct complex SQL queries effortlessly. [Learn more](Visual-Query-Builder) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Artificial Intelligence Support

- **AI Smart Assistance** Enhance your SQL development with AI-powered smart
  completion. [Learn more](AI-Smart-Assistance) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Integrated Cloud Tools

- **Cloud Explorer** Access and manage resources from major cloud providers. [Learn more](AWS-Cloud-explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- **Cloud File Explorer** Integrate smoothly with cloud-based file systems. [Learn more](Cloud-Storage) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## User Interface Configuration

- **Server Configuration** Modify CloudBeaver's server settings. [Learn more](Server-configuration-administration)
- **Product Configuration** Customize various aspects of CloudBeaver. [Learn more](Product-configuration-parameters)

# Table of contents

- [Application overview](CloudBeaver-overview)
- [Demo Server](Demo-Server)
- Administration
   - [Server configuration](Server-configuration-administration)
   - [Create Connection](Create-Connection)
   - [Connection Templates Management](Connection-Templates-Management)
   - Access Management
      - [Users](Users)
      - [Teams](Teams)
      - [Users Provisioning](Administration-Users-Provisioning) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [CloudBeaver authentication methods](Authentication-methods)
     - [Local Access Authentication](Local-Access-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Anonymous Access Configuration](Anonymous-Access-Configuration)
     - [Reverse proxy header authentication](Reverse-proxy-header-authentication)
     - [LDAP](LDAP-Authentication)
     - [Single Sign On](Single-Sign-On) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [SAML](SAML) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [OpenID](OpenID) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [AWS OpenID](AWS-OpenID-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [AWS SAML](AWS-SAML-database-access-via-Okta) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [AWS IAM](AWS-IAM) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [AWS OpenId via Okta](AWS-OpenID-database-access-via-Okta) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Snowflake SSO](Snowflake-OpenID-database-access-via-Okta) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Okta OpenId](Okta-OpenID-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Cognito OpenId](Cognito-OpenID-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [JWT authentication](JWT-authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [NTLM](NTLM-User-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Azure AD authentication](Azure-AD-authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Google authentication](Google-authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - Database authentication methods
     - [Database Native](Authentication-Database-Native) 
     - [Kerberos](Kerberos-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [MongoDB](Authentication-MongoDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Oracle wallet](Authentication-Oracle-Wallet) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [PostgreSQL Pgpass](Authentication-PostgreSQL-Pgpass)
     - [Salesforce](Authentication-Salesforce) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [User credentials storage](User-credentials-storage)
   - [Cloud Explorer](Cloud-Explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [Cloud storage](Cloud-Storage) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [Query Manager](Query-Manager) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [Drivers Management](Drivers-Management) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Supported databases](Supported-databases)
- [Accessibility](Accessibility-Guide)
- [Keyboard shortcuts](Shortcuts)
- Features
   - [Database navigator](Database-Navigator)
     - [DB Navigator toolbar](DB-Navigator-toolbar)
     - [DB Navigator Settings menu](DB-Navigator-Settings-menu)
     - [DB Navigator folders](DB-Navigator-folders)
     - [Simple and Advanced View](Simple-and-Advanced-View)
   - [Data editor](Data-editor)
     - [Data Filters](Data-Filters)
     - [Data Ordering](Data-Ordering)
     - [Value Panel](Value-Panel)
     - [Grouping Panel](Grouping-Panel)
     - [Result details Panel](Result-Details-Panel) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Managing Charts](Managing-Charts) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [JSON and Document View](JSON-and-Document-View) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [Working with Spatial Geographic Information System (GIS) data](Working-with-spatial-GIS-data)
   - [Data export](Data-export)
   - [Data import](Data-import)
   - [Entity Diagrams](Entity-Diagrams) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [SQL Editor](SQL-Editor)
     - [SQL Formatting](SQL-Formatting)
     - [Query Execution Plan](Query-Execution-Plan)
     - [Visual Query Builder](Visual-Query-Builder) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
     - [AI Smart Assistance](AI-Smart-Assistance) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [Log Viewer](Log-Viewer)
   - [Query History](Query-History) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
   - [Resource Manager](Resource-Manager)
   - [Session Manager](Session-Manager) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Installation
- [Installation](Run-Docker-Container)
- [Version upgrade](CloudBeaver-EE-Upgrade) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Workspace backup](CloudBeaver-Workspace-Backup)

## Configuration
- [Server configuration](Server-configuration)  
   - [Configuring server datasources](Configuring-server-datasources)  
   - [Initial data configuration](Initial-data-configuration)  
   - [Password policy](Password-policy)  
   - [Query manager database configuration](Query-manager-database-configuration)  
   - [Server database](Server-Database)
- [CloudBeaver and Nginx](CloudBeaver-and-Nginx)
- [Domain manager](Domain-Manager) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Configuring HTTPS for Jetty server](Configuring-HTTPS-for-Jetty-server)
- [Product configuration parameters](Product-configuration-parameters)
   - [Authentication](Product-settings-authentication)
   - [Theming](Product-settings-theming)
   - [Localization](CloudBeaver-localization)
   - [Database Navigator](Product-settings-navigation-tree)
   - [Data Editor](Product-settings-data-spreadsheet)
   - [SQL Editor](Product-settings-sql-editor)
   - [Log Viewer](Product-settings-log-viewer)
   - [Data Export](Product-settings-data-export)
   - [ERD](Product-settings-erd)
   - [Connections](Product-settings-connections)
- [Command line parameters](Command-line-parameters)
- [Local Preferences](Local-Preferences)

## CloudBeaver AWS
- [Overview](AWS-Overview) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [AWS Settings](AWS-Settings) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Cloud Explorer](AWS-Cloud-explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## CloudBeaver Enterprise Edition
- [Overview](CloudBeaver-EE-Overview)
- [License Management](CloudBeaver-License-Management) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Team Edition
- [Team Edition Overview](DBeaver-TE-Overview) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Getting started with Team Edition](Getting-started-with-Team-Edition) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Team Edition Server Configuration](TE-Server-Configuration) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Projects in Team Edition](Projects-in-Team-Edition) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Teams in Team Edition](Teams-in-Team-Edition) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Team Edition Deployment](https://github.com/dbeaver/team-edition-deploy)
- [Roles in Team Edition](Roles-in-Team-Edition) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Role management](Role-Management) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Git integration in Team Edition](Team-Edition-Git) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Datasets in Team Edition](Datasets-in-Team-Edition) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Deployment
[//]: # (After edits on the site regarding the <!--CMD:SKIP--> tag, these committed lines need to be restored.)

[//]: # (- CloudBeaver Community <!--CMD:SKIP-->)

[//]: # (  - [Docker image]&#40;CloudBeaver-Community-deployment-from-docker-image.md&#41;  <!--CMD:SKIP-->)

[//]: # (  - [AWS Marketplace]&#40;CloudBeaver-Community-deployment-on-the-AWS-Marketplace.md&#41;  <!--CMD:SKIP-->)

[//]: # (  - [Google Cloud]&#40;CloudBeaver-Community-deployment-in-Google-Cloud.md&#41;  <!--CMD:SKIP-->)

[//]: # (  - [Microsoft Azure]&#40;CloudBeaver-Community-deployment-in-Microsoft-Azure.md&#41;  <!--CMD:SKIP-->)
- CloudBeaver AWS 
  - [AWS Marketplace](CloudBeaver-AWS-deployment-on-the-AWS-Marketplace) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Docker image](CloudBeaver-AWS-deployment-from-docker-image) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- CloudBeaver Enterprise 
  - [Docker image](CloudBeaver-Enterprise-deployment-from-docker-image) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [AWS AMI](CloudBeaver-Enterprise-deployment-in-AWS) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Google Cloud](CloudBeaver-Enterprise-deployment-in-Google-Cloud) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Microsoft Azure](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- [Team Edition](Team-Edition-deployment) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Docker Compose](Team-Edition-deployment-with-Docker-Compose) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [AWS AMI](Team-Edition-deployment-with-AWS-AMI) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [GCP Image](Team-Edition-deployment-with-GCP-Image) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Azure Image](Team-Edition-deployment-with-Azure-Image) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Deployment options 
  - [SSL certificate configuration](CloudBeaver-SSL-certificate-configuration) 
  - [How to connect CloudBeaver to a database on a separate machine in Azure](How-to-connect-DBeaver-or-CloudBeaver-to-PostgreSQL-on-a-separate-VM-in-Azure)
  - [Managing CloudBeaver server on AWS](Managing-CloudBeaver-server-on-AWS) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - [Managing Team Edition server on cloud](Managing-DBeaver-Team-Edition-server) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>