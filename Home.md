<!-- META products: [CE, EE, AWS] -->
<!-- DOCTOC SKIP -->

# About CloudBeaver

CloudBeaver is a lightweight web application designed for efficient and secure data management. It supports a wide range
of databases, including SQL, NoSQL, and cloud databases, all accessible through a web browser. Optimized for teamwork,
it simplifies database operations and allows multiple users to collaborate seamlessly in a cloud-based environment.

<div align="center"><img src="images/cloudbeaver-head.png" width="300"/></div>

Out-of-the-box CloudBeaver offers:

* Well-designed and user-friendly interface
* Secure connectivity and multi-layered authentication
* Multiple deployment options
* Collaborative multi-user environment
* Support for a wide range of databases
* Artificial intelligence for building complex SQL queries
* Integration with popular cloud platforms
* Customizable user interface options

# Table of contents

* ## Getting started 
  * [Application overview](CloudBeaver-overview)
  * [License Management](License-Management) ![](images/commercial.png)
  * [Demo Server](Demo-Server)
  * [FAQ](FAQ)

* ## Administration 
  * [Server configuration](Server-configuration-administration)
  * [Create Connection](Create-Connection)
  * [Connection Templates Management](Connection-Templates-Management)
  * ### Access Management 
     * [Users](Users)
     * [Teams](Teams)
     * [Users Provisioning](Administration-Users-Provisioning) ![](images/commercial.png)
  * [CloudBeaver authentication methods](Authentication-methods)
    * [Local Access Authentication](Local-Access-Authentication) ![](images/commercial.png)
    * [Anonymous Access Configuration](Anonymous-Access-Configuration)
    * [Reverse proxy header authentication](Reverse-proxy-header-authentication)
    * [LDAP](LDAP-Authentication)
    * [Single Sign On](Single-Sign-On) ![](images/commercial.png)
    * [SAML](SAML) ![](images/commercial.png)
    * [OpenID](OpenID) ![](images/commercial.png)
    * [AWS OpenID](AWS-OpenID-Authentication) ![](images/commercial.png)
    * [AWS SAML](AWS-SAML-database-access-via-Okta) ![](images/commercial.png)
    * [AWS IAM](AWS-IAM) ![](images/commercial.png)
    * [AWS OpenId via Okta](AWS-OpenID-database-access-via-Okta) ![](images/commercial.png)
    * [Snowflake SSO](Snowflake-OpenID-database-access-via-Okta) ![](images/commercial.png)
    * [Okta OpenID](Okta-OpenID-Authentication) ![](images/commercial.png)
    * [Cognito OpenID](Cognito-OpenID-Authentication) ![](images/commercial.png)
    * [JWT authentication](JWT-authentication) ![](images/commercial.png)
    * [Kerberos authentication](Kerberos-Authentication) ![](images/commercial.png)
    * [NTLM](NTLM-User-Authentication) ![](images/commercial.png)
    * [Microsoft Entra ID authentication](Microsoft-Entra-ID-authentication) ![](images/commercial.png)
    * [Google authentication](Google-authentication) ![](images/commercial.png)
  * ### Network configuration settings 
    * [SSH configuration](SSH-Configuration)
    * [SSL configuration](SSL-Configuration)
  * ### Database authentication methods 
    * [Database Native](Authentication-Database-Native) 
    * [MongoDB](Authentication-MongoDB) ![](images/commercial.png)
    * [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) ![](images/commercial.png)
    * [Oracle wallet](Authentication-Oracle-Wallet) ![](images/commercial.png)
    * [PostgreSQL Pgpass](Authentication-PostgreSQL-Pgpass)
    * [Salesforce](Authentication-Salesforce) ![](images/commercial.png)
  * [User credentials storage](User-credentials-storage)
  * ### Cloud databases configuration 
    * [Cloud Explorer](Cloud-Explorer) ![](images/commercial.png)
    * [Cloud storage](Cloud-Storage) ![](images/commercial.png)
    * [AWS Settings](AWS-Settings) ![](images/commercial.png)
  * [Query Manager](Query-Manager) ![](images/commercial.png)
  * [Drivers Management](Drivers-Management) ![](images/commercial.png)
  * [Accessibility](Accessibility-Guide)
  * [Keyboard shortcuts](Shortcuts)
  * [Azure Permissions](Azure-Permissions) ![](images/commercial.png)
* ## Features 
   * [Database navigator](Database-Navigator)
     * [Toolbar](DB-Navigator-toolbar)
     * [Settings menu](DB-Navigator-Settings-menu)
     * [Folders](DB-Navigator-folders)
     * [Simple and Advanced View](Simple-and-Advanced-View)
   * [Metadata editor](Database-Object-Editor)
   * [Properties editor](Properties-Editor)
   * [Data editor](Data-editor)
     * [Data Filters](Data-Filters)
     * [Data Ordering](Data-Ordering)
     * [Value Panel](Value-Panel)
     * [Grouping Panel](Grouping-Panel)
     * [Result details Panel](Result-Details-Panel) ![](images/commercial.png)
     * [Managing Charts](Managing-Charts) ![](images/commercial.png)
     * [JSON and Document View](JSON-and-Document-View) ![](images/commercial.png)
     * [Working with Spatial Geographic Information System (GIS) data](Working-with-spatial-GIS-data)
   * [Data export](Data-export)
   * [Data import](Data-import)
   * [Entity Diagrams](Entity-Diagrams) ![](images/commercial.png)
   * [SQL Editor](SQL-Editor)
     * [SQL Formatting](SQL-Formatting)
     * [Query Execution Plan](Query-Execution-Plan)
     * [Visual Query Builder](Visual-Query-Builder) ![](images/commercial.png)
   * [AI Assistance](AI-Smart-Assistance) ![](images/commercial.png)
     * [AI Smart-completion](AI-smart-completion) ![](images/commercial.png)
     * [AI Commands](AI-command) ![](images/commercial.png)
     * [AI Assistance settings](AI-Assistance-settings) ![](images/commercial.png)
   * [Client Side Commands](Client-Side-Scripting)
   * [Auto and Manual commit modes](Auto-and-Manual-commit-modes)
   * [Log Viewer](Log-Viewer)
   * [Query History](Query-History) ![](images/commercial.png)
     * [How to access query history database](How-to-access-query-history-database) ![](images/commercial.png)
   * [Resource Manager](Resource-Manager)
   * [Session Manager](Session-Manager) ![](images/commercial.png)
   * [DBeaver Proxy driver](DBeaver-Proxy-driver) ![](images/commercial.png)
     * [Connect Tableau to a database using DBeaver Proxy Driver](Connect-Tableau-to-a-database-using-DBeaver-Proxy-Driver) ![](images/commercial.png)

* ## Databases 
  * [Supported databases](Supported-databases)
  * ### File drivers 
    * [Multi Source](Database-driver-Files-MultiSource) ![](images/commercial.png)
    * [CSV](Database-driver-CSV) ![](images/commercial.png)
    * [JSON](Database-driver-JSON) ![](images/commercial.png)
    * [Parquet](Database-driver-Parquet) ![](images/commercial.png)
    * [XLSX](Database-driver-XLSX) ![](images/commercial.png)
    * [XML](Database-driver-XML) ![](images/commercial.png)

* ## Server configuration 
  * [Server configuration](Server-configuration)  
     * [Configuring server datasource's](Configuring-server-datasources)  
     * [Initial data configuration](Initial-data-configuration)  
     * [Password policy](Password-policy)  
     * [Secret Providers](Secret-Providers) ![](images/commercial.png)
     * [Query manager database configuration](Query-manager-database-configuration)  
     * [Server database](Server-Database)
  * [Domain manager](Domain-Manager) ![](images/commercial.png)
  * [Product configuration parameters](Product-configuration-parameters)
     * [Authentication](Product-settings-authentication)
     * [Localization](CloudBeaver-localization)
     * [Database Navigator](Product-settings-navigation-tree)
     * [Data Editor](Product-settings-data-spreadsheet)
     * [Data Export](Product-settings-data-export)
     * [ERD](Product-settings-erd)
     * [Connections](Product-settings-connections)
  * [Log customization](Log-customization)
  * [Command line parameters](Command-line-parameters)
  * [Local Preferences](Local-Preferences)
  * ### API 
    * [Server API explorer](Server-API-explorer)
    * [API token generation](Generate-API-access-token) ![](images/commercial.png)

* ## CloudBeaver editions 
  * [AWS edition](AWS-Overview) ![](images/commercial.png)
  * [Enterprise edition](CloudBeaver-Enterprise) ![](images/commercial.png)

* ## Deployment 
  * [Deployment options](CloudBeaver-Deployment) 
    * CloudBeaver Enterprise
      * [Docker compose](CloudBeaver-Enterprise-deployment-from-docker-compose) ![](images/commercial.png)
      * [AWS AMI](CloudBeaver-Enterprise-deployment-in-AWS) ![](images/commercial.png)
      * [Google Cloud](CloudBeaver-Enterprise-deployment-in-Google-Cloud) ![](images/commercial.png)
      * [Microsoft Azure](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure) ![](images/commercial.png)
      * [AWS ECS](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/AWS/ecs-fargate)
      * [Kubernetes](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/k8s)
    * CloudBeaver AWS
      * [AWS Marketplace](CloudBeaver-AWS-deployment-on-the-AWS-Marketplace) ![](images/commercial.png)
      * [AWS AMI](CloudBeaver-AWS-Edition-deployment-in-AWS) ![](images/commercial.png)
    * CloudBeaver Community <!--CMD:SKIP-->
      * [Docker image](CloudBeaver-Community-deployment-from-docker-image)  <!--CMD:SKIP-->
      * [AWS Marketplace](CloudBeaver-Community-deployment-on-the-AWS-Marketplace)  <!--CMD:SKIP-->
      * [Google Cloud](CloudBeaver-Community-deployment-in-Google-Cloud)  <!--CMD:SKIP-->
      * [Microsoft Azure](CloudBeaver-Community-deployment-in-Microsoft-Azure)  <!--CMD:SKIP-->
    * Additional setup and management
      * [Version update](CloudBeaver-Enterprise-Update) ![](images/commercial.png)
      * [Workspace backup](CloudBeaver-Workspace-Backup)
      * [SSL certificate configuration](CloudBeaver-SSL-certificate-configuration)
      * [How to change Java security properties](How-to-change-Java-security-properties)
      * [How to connect CloudBeaver to a database on a separate machine in Azure](How-to-connect-DBeaver-or-CloudBeaver-to-PostgreSQL-on-a-separate-VM-in-Azure)
      * [Proxy configuration](Proxy-Configuration)
      * [Configuring HTTPS for Jetty server](Configuring-HTTPS-for-Jetty-server)

* ## Development <!--CMD:SKIP-->
  * [Build and deploy from sources](Build-and-deploy) <!--CMD:SKIP-->
  * Frontend <!--CMD:SKIP-->
    * [Frontend technical overview](Frontend-technical-overview) <!--CMD:SKIP-->
    * [Frontend development guidelines](Frontend-development-guidelines) <!--CMD:SKIP-->
    * [Styling components](CloudBeaver-Styling-components) <!--CMD:SKIP-->
    * [Plugin system](Plugin-system) <!--CMD:SKIP-->
      * [Custom Plugin](Custom-Plugin) <!--CMD:SKIP-->
    * [Package localization](Package-localization) <!--CMD:SKIP-->
    * [Resource Loading](Resource-Loading) <!--CMD:SKIP-->
  * [Server architecture](Server-Architecture) <!--CMD:SKIP-->
  * [Adding new database drivers](Adding-new-database-drivers) <!--CMD:SKIP-->
  * [Code of Conduct](Code-of-Conduct) <!--CMD:SKIP-->
  * [Develop in Eclipse](Develop-in-Eclipse) <!--CMD:SKIP-->
  * [Develop in IDEA](Develop-in-IDEA) <!--CMD:SKIP-->
  * [Develop in VS Code](Develop-in-VS-Code) <!--CMD:SKIP-->