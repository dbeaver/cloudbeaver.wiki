<!-- DOCTOC SKIP -->

# About CloudBeaver

CloudBeaver is a lightweight web application designed for comprehensive data management. It allows you to work with
various data sources, including SQL, NoSQL, and cloud databases, all through a single secure cloud solution accessible
via a browser.

<p align="center">
  <img src="https://dbeaver.com/wp-content/uploads/2022/12/f76a5d1e-33fa-4663-84cd-100d8da1a119-1-300x300-1.png">
</p>

## Multiple Database Support and Drivers Management

- _Databases Support_: Interact with different databases through a unified
  interface. [Learn more](https://dbeaver.com/docs/cloudbeaver/Supported-databases/) <br>
- _Drivers Management_: Create custom drivers and edit existing ones. [Learn more](Drivers-Management)

## Secure Connectivity and Authentication

- _Centralized Access_: Facilitate a centralized access management
  system. [Learn more](Administration-Users-Provisioning)<br>
- _Connection Access Management_: Harness administrator privileges to manage user access for shared
  connections. [Learn more](Create-Connection#connection-access-management)<br>

## Data and SQL Management

- _Data Management_: Use flexible data filters and switch between views for interactive data
  handling. [Learn more](Data-editor)<br>
- _SQL Development Tools_: Enhance your SQL development with autocomplete and syntax
  highlighting. [Learn more](SQL-Editor)<br>
- _Script Execution_: Execute and manage scripts efficiently. [Learn more](SQL-Editor#script-execution)<br>
- _Data Export_: Easily export your data to various formats. [Learn more](Data-export)<br>
- _Data Import_: Import files into your database with ease. [Learn more](Data-import)<br>
- _Data Types_: Manage and display diverse data types.

## Entity Relationship Diagrams and Visual Query Builder

- _ER Diagrams_: Visualize database schemas and relationships. [Learn more](Entity-Diagrams)<br>
- _Visual Query Builder_: Construct complex SQL queries effortlessly. [Learn more](Visual-Query-Builder)

## Artificial Intelligence Support

- _AI Smart Assistance_: Enhance your SQL development with AI-powered smart
  completion. [Learn more](AI-Smart-Assistance)

## Integrated Cloud Tools

- _Cloud Explorer_: Access and manage resources from major cloud providers. [Learn more](AWS-Cloud-explorer)<br>
- _Cloud File Explorer_: Integrate smoothly with cloud-based file systems. [Learn more](Cloud-Storage)

## User Interface Configuration

- _Server Configuration_: Modify CloudBeaver's server settings. [Learn more](Server-configuration-administration)<br>
- _Product Configuration_: Customize various aspects of CloudBeaver. [Learn more](Product-configuration-parameters)


# Table of contents

- [Application overview](CloudBeaver-overview)
- [Demo Server](Demo-Server)
- Administration
   - [Server configuration](Server-configuration-administration)
   - [Connection Templates Management](Connection-Templates-Management)
   - Access Management
      - [Users](Users)
      - [Teams](Teams)
      - [Users Provisioning](Administration-Users-Provisioning) ![PRO feature](images/commercial.png)
      - [Password policy](Password-policy)
   - Authentication methods
     - [Local Access Authentication](Local-Access-Authentication)
     - [Anonymous Access Configuration](Anonymous-Access-Configuration)
     - [Reverse proxy header authentication](Reverse-proxy-header-authentication)
     - [LDAP](LDAP-Authentication)
     - [Single Sign On](Single-Sign-On) ![PRO feature](images/commercial.png)
     - [SAML](SAML) ![PRO feature](images/commercial.png)
     - [OpenID](OpenID) ![PRO feature](images/commercial.png)
     - [AWS OpenID](AWS-OpenID-Authentication) ![PRO feature](images/commercial.png)
     - [AWS SAML](AWS-SAML-database-access-via-Okta) ![PRO feature](images/commercial.png)
     - [AWS IAM](AWS-IAM) ![PRO feature](images/commercial.png)
     - [AWS OpenId via Okta](AWS-OpenID-database-access-via-Okta) ![PRO feature](images/commercial.png)
     - [Snowflake SSO](Snowflake-OpenID-database-access-via-Okta) ![PRO feature](images/commercial.png)
     - [Okta OpenId](Okta-OpenID-Authentication) ![PRO feature](images/commercial.png)
     - [Cognito OpenId](Cognito-OpenID-Authentication) ![PRO feature](images/commercial.png)
     - [JWT authentication](JWT-authentication) ![PRO feature](images/commercial.png)
     - [NTLM](NTLM-User-Authentication) ![PRO feature](images/commercial.png)
     - [Azure AD authentication](Azure-AD-authentication) ![PRO feature](images/commercial.png)
     - [Google authentication](Google-authentication) ![PRO feature](images/commercial.png)
   - [User credentials storage](User-credentials-storage)
   - [Cloud Explorer](Cloud-Explorer) ![PRO feature](images/commercial.png)
   - [Cloud storage](Cloud-storage) ![PRO feature](images/commercial.png)
   - [Query Manager](Query-Manager) ![PRO feature](images/commercial.png)
   - [Drivers Management](Drivers-Management) ![PRO feature](images/commercial.png)
- [Supported databases](Supported-databases)
- [Localization](CloudBeaver-localization)
- Features
   - [Create Connection](Create-Connection)
   - [Database navigator](Database-navigator)
     - [DB Navigator toolbar](DB-Navigator-toolbar)
     - [DB Navigator Settings menu](DB-Navigator-Settings-menu)
     - [DB Navigator folders](DB-Navigator-folders)
     - [Simple and Advanced View](Simple-and-Advanced-View)
   - [Data editor](Data-editor)
     - [Data Filters](Data-Filters)
     - [Data Ordering](Data-Ordering)
     - [Value Panel](Value-Panel)
     - [Grouping Panel](Grouping-Panel)
     - [Managing Charts](Managing-Charts) ![PRO feature](images/commercial.png)
     - [JSON and Document View](JSON-and-Document-View)
   - [Data export](Data-export)
   - [Data import](Data-import)
   - [Entity Diagrams](Entity-Diagrams) ![PRO feature](images/commercial.png)
   - [SQL Editor](SQL-Editor)
     - [Query Execution Plan](Query-Execution-Plan)
     - [Visual Query Builder](Visual-Query-Builder) ![PRO feature](images/commercial.png)
     - [AI Smart Assistance](AI-Smart-Assistance) ![PRO feature](images/commercial.png)
   - [Log Viewer](Log-Viewer)
   - [Query History](Query-History) ![PRO feature](images/commercial.png)
   - [Resource Manager](Resource-Manager)

## Installation
- [Installation](run-docker-container)
- [Version upgrade](CloudBeaver-EE-Upgrade)
- [Workspace backup](CloudBeaver-Workspace-Backup)

## Configuration
- [Server configuration](Server-configuration)
   - [Query manager database configuration](Query-manager-database-configuration) ![PRO feature](images/commercial.png)
- [Configuring server datasources](Configuring-server-datasources)
   - [Connection configuration](Connection-configuration) 
- [CloudBeaver and Nginx](CloudBeaver-and-Nginx)
- [Domain manager](Domain-Manager)
- [Configuring HTTPS for Jetty server](Configuring-HTTPS-for-Jetty-server)
- [Product configuration parameters](Product-configuration-parameters)
   - [Authentication](Product-settings-authentication)
   - [Theming](Product-settings-theming)
   - [Localization](Product-settings-localization)
   - [Database Navigator](Product-settings-navigation-tree)
   - [Data Editor](Product-settings-data-spreadsheet)
   - [SQL Editor](Product-settings-sql-editor)
   - [Log Viewer](Product-settings-log-viewer)
   - [Data Export](Product-settings-data-export)
   - [ERD](Product-settings-erd)
   - [Connections](Product-settings-connections)
- [Command line parameters](Command-line-parameters)
- [Local Preferences](Local-Preferences)

## CloudBeaver EE for AWS
- [Overview](AWS-Overview)
- [AWS Settings](AWS-Settings)
- [Cloud Explorer](AWS-Cloud-explorer)

## CloudBeaver Enterprise Edition
- [Overview](CloudBeaver-EE-Overview)
- [License Management](CloudBeaver-License-Management)

## Team Edition
- [Team Edition Overview](DBeaver-TE-Overview)
- [Getting started with Team Edition](Getting-started-with-Team-Edition)
- [Team Edition Server Configuration](TE-Server-Configuration)
- [Projects in Team Edition](Projects-in-Team-Edition)
- [Teams in Team Edition](Teams-in-Team-Edition)
- [Team Edition Deployment](https://github.com/dbeaver/team-edition-deploy)
- [Roles in Team Edition](Roles-in-Team-Edition)
- [Git integration in Team Edition](Team-Edition-Git)
- [Datasets in Team Edition](Datasets-in-Team-Edition)

## Deployment
- CloudBeaver Community
  - [Docker image](CloudBeaver-Community-deployment-from-docker-image) 
  - [AWS Marketplace](CloudBeaver-Community-deployment-on-the-AWS-Marketplace) 
  - [Google Cloud](CloudBeaver-Community-deployment-in-Google-Cloud) 
  - [Microsoft Azure](CloudBeaver-Community-deployment-in-Microsoft-Azure) 
- CloudBeaver AWS 
  - [AWS Marketplace](CloudBeaver-AWS-deployment-on-the-AWS-Marketplace) 
  - [Docker image](CloudBeaver-AWS-deployment-from-docker-image) 
- CloudBeaver Enterprise 
  - [Docker image](CloudBeaver-Enterprise-deployment-from-docker-image) 
  - [AWS AMI](CloudBeaver-Enterprise-deployment-in-AWS)
  - [Google Cloud](CloudBeaver-Enterprise-deployment-in-Google-Cloud) 
  - [Microsoft Azure](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure)
- Deployment options 
  - [SSL certificate configuration](CloudBeaver-SSL-certificate-configuration) 
  - [How to connect CloudBeaver to a database on a separate machine in Azure](How-to-connect-DBeaver-or-CloudBeaver-to-PostgreSQL-on-a-separate-VM-in-Azure)
