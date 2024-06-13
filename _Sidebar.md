<!-- DOCTOC SKIP -->

#### CloudBeaver Documentation
![PRO feature](images/commercial.png) - PRO feature  <!--CMD:SKIP-->

#### User Guide  

- [[Application overview|CloudBeaver-overview]]
- [[Demo Server|Demo-Server]]
- [[Administration]]
   - [[Server configuration|Server-configuration-administration]]
   - [[Connection Templates Management|Connection-Templates-Management]]
   - Access Management
      - [[Users]]
      - [[Teams]]
      - [[Users Provisioning|Administration-Users-Provisioning]]![PRO feature](images/commercial.png)
      - [[Password policy|Password-policy]]
   - [[Authentication methods|Authentication-methods]]
     - [[Local Access Authentication|Local-Access-Authentication]]
     - [[Anonymous Access Configuration|Anonymous-Access-Configuration]]
     - [[Reverse proxy header authentication|Reverse-proxy-header-authentication]]
     - [[LDAP|LDAP-Authentication]]
     - [[Single Sign On|Single-Sign-On]]![PRO feature](images/commercial.png)
     - [[SAML|SAML]]![PRO feature](images/commercial.png)
     - [[OpenID|OpenID]]![PRO feature](images/commercial.png)
     - [[AWS OpenID|AWS-OpenID-Authentication]]![PRO feature](images/commercial.png)
     - [[AWS SAML|AWS-SAML-database-access-via-Okta]]![PRO feature](images/commercial.png)
     - [[AWS IAM|AWS-IAM]]![PRO feature](images/commercial.png)
     - [[AWS OpenId via Okta|AWS-OpenID-database-access-via-Okta]]![PRO feature](images/commercial.png)
     - [[Snowflake SSO|Snowflake-OpenID-database-access-via-Okta]]![PRO feature](images/commercial.png)
     - [[Okta OpenId|Okta-OpenID-Authentication]]![PRO feature](images/commercial.png)
     - [[Cognito OpenId|Cognito-OpenID-Authentication]]![PRO feature](images/commercial.png)
     - [[JWT authentication|JWT-authentication]]![PRO feature](images/commercial.png)
     - [[NTLM|NTLM-User-Authentication]]![PRO feature](images/commercial.png)
     - [[Azure AD authentication|Azure-AD-authentication]]![PRO feature](images/commercial.png)
     - [[Google authentication|Google-authentication]]![PRO feature](images/commercial.png)
   - [[User credentials storage|User-credentials-storage]]
   - [[Cloud Explorer|Cloud-Explorer]]![PRO feature](images/commercial.png)
   - [[Cloud storage|Cloud-storage]]![PRO feature](images/commercial.png)
   - [[Query Manager|Query-Manager]]![PRO feature](images/commercial.png)
   - [[Drivers Management|Drivers-Management]]![PRO feature](images/commercial.png)
- [[Supported databases|Supported-databases]]
- [[Localization|CloudBeaver-localization]]
- Features
   - [[Create Connection|Create-Connection]]
   - [[Database navigator|Database-navigator]]
     - [[DB Navigator toolbar|DB-Navigator-toolbar]]
     - [[DB Navigator Settings menu|DB-Navigator-Settings-menu]]
     - [[DB Navigator folders|DB-Navigator-folders]]
     - [[Simple and Advanced View|Simple-and-Advanced-View]]
   - [[Data editor|Data-editor]]
     - [[Data Filters|Data-Filters]]
     - [[Data Ordering|Data-Ordering]]
     - [[Value Panel|Value-Panel]]
     - [[Grouping Panel|Grouping-Panel]]
     - [[Managing Charts|Managing-Charts]]![PRO feature](images/commercial.png)
     - [[JSON and Document View|JSON-and-Document-View]]
     - [[Working with spatial/GIS data|Working-with-spatial-GIS-data]] <!--CMD:SKIP-->
   - [[Data export|Data-export]]
   - [[Data import|Data-import]]
   - [[Entity Diagrams|Entity-Diagrams]]![PRO feature](images/commercial.png)
   - [[SQL Editor|SQL-Editor]]
     - [[Query Execution Plan|Query-Execution-Plan]]
     - [[Visual Query Builder|Visual-Query-Builder]]![PRO feature](images/commercial.png)
     - [[AI Smart Assistance|AI-Smart-Assistance]]![PRO feature](images/commercial.png)
   - [[Log Viewer|Log-Viewer]]
   - [[Query History|Query-History]]![PRO feature](images/commercial.png)
   - [[Resource Manager|Resource-Manager]]


Installation  

- [[Installation|run-docker-container]]
- [[Version upgrade|CloudBeaver-EE-Upgrade]]
- [[Workspace backup|CloudBeaver-Workspace-Backup]]

Configuration   

- [[Server configuration|Server-configuration]]
   - [[Query manager database configuration|Query-manager-database-configuration]]![PRO feature](images/commercial.png)
- [[Configuring server datasources|Configuring-server-datasources]]
   - [[Connection configuration|Connection-configuration]] 
- [[CloudBeaver and Nginx|CloudBeaver-and-Nginx]]
- [[Domain Manager|Domain-Manager]]
- [[Configuring HTTPS for Jetty server|Configuring-HTTPS-for-Jetty-server]]
- [[Product configuration parameters|Product-configuration-parameters]]
   - [[Authentication|Product-settings-authentication]]
   - [[Theming|Product-settings-theming]]
   - [[Localization|Product-settings-localization]]
   - [[Database Navigator|Product-settings-navigation-tree]]
   - [[Data Editor|Product-settings-data-spreadsheet]]
   - [[SQL Editor|Product-settings-sql-editor]]
   - [[Log Viewer|Product-settings-log-viewer]]
   - [[Data Export|Product-settings-data-export]]
   - [[ERD|Product-settings-erd]]
   - [[Connections|Product-settings-connections]]
- [[Command line parameters|Command-line-parameters]]
- [[Local Preferences|Local-Preferences]]

CloudBeaver EE for AWS
- [[Overview|AWS-Overview]]
- [[AWS Settings|AWS-Settings]]
- [[Cloud Explorer|AWS-Cloud-explorer]]

CloudBeaver Enterprise Edition
- [[Overview|CloudBeaver-EE-Overview]]
- [[License Management|CloudBeaver-License-Management]]

Team Edition

- [[Team Edition Overview|DBeaver-TE-Overview]]
- [[Getting started with Team Edition|Getting-started-with-Team-Edition]]
- [[Team Edition Server Configuration|TE-Server-Configuration]]
- [[Projects|Projects-in-Team-Edition]]
- [[Teams|Teams-in-Team-Edition]]
- [Team Edition Deployment](https://github.com/dbeaver/team-edition-deploy)
- [[Roles in Team Edition|Roles-in-Team-Edition]]
- [[Git integration in Team Edition|Team-Edition-Git]]
- [[Datasets in Team Edition|Datasets-in-Team-Edition]]

Deployment 

- CloudBeaver Community
  - [[Docker image|CloudBeaver-Community-deployment-from-docker-image]] 
  - [[AWS Marketplace|CloudBeaver-Community-deployment-on-the-AWS-Marketplace]] 
  - [[Google Cloud|CloudBeaver-Community-deployment-in-Google-Cloud]] 
  - [[Microsoft Azure|CloudBeaver-Community-deployment-in-Microsoft-Azure]] 
- CloudBeaver AWS 
  - [[AWS Marketplace|CloudBeaver-AWS-deployment-on-the-AWS-Marketplace]] 
  - [[Docker image|CloudBeaver-AWS-deployment-from-docker-image]] 
- CloudBeaver Enterprise 
  - [[Docker image|CloudBeaver-Enterprise-deployment-from-docker-image]] 
  - [[AWS AMI|CloudBeaver-Enterprise-deployment-in-AWS]]
  - [[Google Cloud|CloudBeaver-Enterprise-deployment-in-Google-Cloud]] 
  - [[Microsoft Azure|CloudBeaver-Enterprise-deployment-in-Microsoft-Azure]]
- Deployment options 
  - [[SSL certificate configuration|CloudBeaver-SSL-certificate-configuration]] 
  - [[How to connect CloudBeaver to a database on a separate machine in Azure|How-to-connect-DBeaver-or-CloudBeaver-to-PostgreSQL-on-a-separate-VM-in-Azure]]

Development <!--CMD:SKIP-->

- [[Build and deploy from sources|build-and-deploy]] <!--CMD:SKIP-->
- Frontend <!--CMD:SKIP-->
  - [[Frontend technical overview|Frontend-technical-overview]] <!--CMD:SKIP-->
  - [[Frontend development guidelines|Frontend-development-guidelines]] <!--CMD:SKIP-->
  - [[Styling components|CloudBeaver-Styling-components]] <!--CMD:SKIP-->
  - [[Plugin system|Plugin-system]] <!--CMD:SKIP-->
  - [[Package localization|Package-localization]] <!--CMD:SKIP-->
  - API <!--CMD:SKIP-->
    - [[Resource Loading|Resource-Loading]] <!--CMD:SKIP-->
- [[Server architecture|Server-architecture]] <!--CMD:SKIP-->
- [[Server API explorer|Server-API-explorer]] <!--CMD:SKIP-->
- [[Adding new database drivers|Adding-new-database-drivers]] <!--CMD:SKIP-->
- [[Code of Conduct|Code-of-Conduct]] <!--CMD:SKIP-->
- [[Develop in Eclipse|Develop-in-Eclipse]] <!--CMD:SKIP-->
- [[Develop in IDEA|Develop-in-IDEA]] <!--CMD:SKIP-->
- [[Develop in VS Code|Develop-in-VS-Code]] <!--CMD:SKIP-->
