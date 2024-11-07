<!-- META products: [TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Team Edition cluster](#team-edition-cluster)
  - [Internal services](#internal-services)
  - [Data storage](#data-storage)
  - [Communication and synchronization](#communication-and-synchronization)
- [Desktop and web clients](#desktop-and-web-clients)
- [License and Domain managers](#license-and-domain-managers)
<!-- END doctoc -->


### Overview

The DBeaver Team Edition architecture is built around a central cluster that needs to be deployed within the company’s
private network. The cluster works with web and desktop clients, so users can access databases in either way while
keeping everything consistent.

![](images/te/architecture/core-cluster.png)

The architecture includes three main parts:

1. **Team Edition cluster:**
   The Team Edition cluster is the core of the Team Edition architecture. It manages all key functions, such as user
   authentication, project management, and access control. Deployed within a closed network or in the cloud, the cluster
   gives organizations complete control over their data and infrastructure.

> For more information on deployment, see [Team Edition deployment guide](Team-Edition-deployment).

Besides these core functions, the cluster has an HTTP gateway that helps manage web traffic. The gateway
takes all incoming user requests, like those using the Team Edition web interface. It then sends these requests to
the right components in the Team Edition cluster.

2. **Desktop and web clients:**
    - **Desktop:** A full-featured desktop application used for advanced database management.
    - **Web:** A web-based client for database access, offering the same core features in a browser-based environment.

3. **License and Domain managers:**
    - **License manager:** Manages product licenses, allowing administrators to update or modify licenses through a
      central cluster.
    - **Domain Manager:** Simplifies the process of configuring HTTPS certificates and domain for accessing the Team
      Edition cluster.

> **Note:** The License manager and Domain manager are optional services and are not included in the deployment.

The following sections provide a detailed overview of each part:

### Team Edition cluster

The Team Edition cluster uses containerized microservices orchestrated with **Docker** or **Kubernetes**. The
cluster divides the services into separate services:

![](images/te/architecture/services-within-the-cluster.png)

#### Internal services

- **Domain controller (DC):** Handles authentication and authorization. To learn more,
  see [Authentication methods](Authentication-methods) and [Roles in Team Edition](Roles-in-Team-Edition).
- **Task manager (TM):** Manages tasks and scheduled operations, such as data exports or backups.
- **[Query manager (QM)](Query-Manager):** Tracks and stores the history of all queries executed by users.
- **[Resource manager (RM)](Resource-Manager):** Handles shared resources, including scripts and connection
  configurations, storing this data in the internal database.
- **CB Web Services:** Provides web-based interfaces and API access for managing the Team Edition.

> Domain controller, Task manager, and Query manager are isolated from external access.
>
> ![](images/te/architecture/internal-database.png)
>
> They all use a centralized PostgreSQL database to store their respective data:
> - **Task manager:** Uses the **TM** scheme to store task scheduling and related information.
> - **Query manager:** Logs query history in the **QM** scheme.
> - **Domain controller:** Stores authentication data, such as user credentials and role assignments, in the **DC**
    scheme.

#### Data storage

- **Internal database:** Stores authentication details, user profiles, query history, task schedules, and other system
  data in the PostgreSQL database. You can change it to an external PostgreSQL, Oracle, MySQL database, or
  managed database (e.g., RDS). For more details on the internal database, see [Server Database](Server-Database).
- **File storage:** A Linux or cloud-based file system where project resources, including scripts, configurations, and
  diagrams, are stored.

> File storage uses Docker volumes, which are deployed on the host machine or within other virtual file
> systems (VFS), such as Kubernetes.

#### Communication and synchronization

- **Kafka Queue Manager (QM) Controller:** Handles asynchronous communication between services within the cluster. It
  propagates events, such as updates to shared resources, allowing changes to be reflected in real-time for all users.
  Kafka manages tasks like notifying users when scripts are updated by others or when actions are completed.

> **Note:** Kafka is stateless, and its data is cleared after a restart.

- **HTTP gateway:** Acts as the main entry point for all external requests in the Team Edition cluster. It handles
  incoming `GraphQL`, `HTTP`, `REST`, and `proxy` requests from both web and desktop clients.

  </br>The gateway leverages **NGINX** to manage traffic efficiently. NGINX balances the load, ensuring that requests
  are
  distributed across services to maintain performance and availability. It works as a reverse proxy, routing incoming
  client requests to the appropriate internal services.

### Desktop and web clients

Team Edition supports both desktop and web-based access. Both clients synchronize with the Team Edition cluster,
ensuring that projects, scripts, and connections are consistent across both interfaces.

- **Desktop client:**
  The desktop client provides a comprehensive, feature-rich environment for advanced database management. Users can
  create and manage connections, execute queries, and work with database objects directly from their local machine,
  leveraging the full capabilities of the DBeaver platform. The desktop client is suitable for users who prefer a more
  powerful, resource-intensive environment.

- **Web client:**
  The web client offers a lightweight, browser-based interface for database access. It provides the core features of the
  desktop application but can be accessed from anywhere via a browser. The web client is ideal for users who need remote
  access or prefer a more simplified interface without the need for local installations.

### License and Domain managers

Team Edition uses external services hosted on DBeaver’s private servers, which are not included in the deployment
package. These services are optional and not required for basic operations, allowing the cluster to function
independently without internet access.

- **License manager:** Verifies and updates licenses for Team Edition. Admins manage license info, like user
  allocations, through this service, which requires internet access. In offline environments, manual license generation
  is possible, but internet access is necessary for initial setup or updates.

> **Note:** Temporary internet access is required in fully isolated environments for license verification and updates.

- **Domain Manager:** Simplifies HTTPS certificate and custom domain setup. Admins can configure
  global subdomains (e.g., `yourcompany.databases.team`) or use custom domains. For more details,
  see [Domain Manager](Domain-Manager).

> **Note:** Manual setup is required for domains and certificates in fully isolated environments.