<!-- frontmatter client=Web description="Definitions of terms used in CloudBeaver." -->
<!-- META products: [CE, EE, AWS, GCP] -->
<!-- START doctoc -->
#### Table of contents
- [Cloud Explorer](#cloud-explorer)
- [Cloud Storage](#cloud-storage)
- [Connection](#connection)
- [Connection type](#connection-type)
- [Connections](#connections)
- [Data Editor](#data-editor)
- [Database Object Editor](#database-object-editor)
- [Datasource](#datasource)
- [Domain Manager](#domain-manager)
- [Easy Configuration](#easy-configuration)
- [ERD](#erd)
- [Private connection](#private-connection)
- [Private project](#private-project)
- [Properties Editor](#properties-editor)
- [DBeaver Proxy Driver](#dbeaver-proxy-driver)
- [Query History](#query-history)
- [Query Manager](#query-manager)
- [Resource Manager](#resource-manager)
- [Server Configuration](#server-configuration)
- [Server database](#server-database)
- [Session Manager](#session-manager)
- [Shared project](#shared-project)
- [Shared connection](#shared-connection)
- [SQL Editor](#sql-editor)
- [Team](#team)
- [User](#user)
- [Visual Query Builder](#visual-query-builder)
- [Workspace](#workspace)
<!-- END doctoc -->


## Cloud Explorer

A tool for connecting to databases hosted in AWS, Google Cloud, and Microsoft Azure. Database endpoints are read directly from each
cloud provider, so users don't need to configure every connection manually. [Learn more](Cloud-Explorer)

## Cloud Storage

A file manager for Amazon S3 and Google Cloud Storage. It supports SQL scripts and other files. Users can open CSV files
with a flat-file driver. [Learn more](Cloud-Storage)

## Connection

A saved database connection configuration, also called a datasource, with a driver, host, port, database, authentication
settings, and optional network settings. Each connection belongs to a Private or Shared project. [Learn more](Create-Connection)

## Connection type

A named set of settings assigned to a connection. For example, Test can identify staging databases, while Production can
identify live databases. It controls autocommit mode and background color. [Learn more](Connection-Types)

## Connections

The Navigator Tree is a hierarchy of database connections, database objects, and folders. [Learn more](Database-Navigator)

## Data Editor

A data grid for viewing and editing data from database tables, other database objects, and query results. It also displays
the results of custom SQL queries. [Learn more](Data-editor)

## Database Object Editor

A web-based tabbed workspace for inspecting and managing database objects. Data and Diagram tabs appear where supported.
[Learn more](Database-Object-Editor)

## Datasource

A saved database connection configuration, also called a connection, with a driver, host, port, database, authentication
settings, and optional network settings. [Learn more](Create-Connection)

## Domain Manager

A configuration page for the domain name and SSL certificate of a CloudBeaver instance. It supports automatically
generated domains and manually configured domains and certificates. [Learn more](Domain-Manager)

## Easy Configuration

The initial browser-based setup wizard for a newly deployed CloudBeaver server. [Learn more](Administration)

## ERD

An entity relationship diagram that visualizes database structure and table relationships. [Learn more](Entity-Diagrams)

## Private connection

A connection in a private project. It is visible only to the project
owner. [Learn more](Create-Connection#private-and-shared-connections)

## Private project

A project that only its owner can access. Users can create, edit, and delete scripts in this project. [Learn more](Resource-Manager)

## Properties Editor

The Properties tab of the Database Object Editor. It lets users view and manage supported properties of a selected
database item. Database-specific tabs and controls let users manage supported sub-entities. [Learn
more](Properties-Editor)

## DBeaver Proxy Driver

A JDBC driver that lets external applications connect to databases configured in CloudBeaver through a single proxy
driver. [Learn more](DBeaver-Proxy-driver)

## Query History

A list of queries that the current user has run, with their SQL text, execution time, affected rows,
connection details, and results. [Learn more](Query-History)

## Query Manager

A list of queries executed by all users and their details. Depending on their permissions, administrators can see SQL
text, execution time, affected rows, connection details, and execution results. [Learn more](Query-Manager)

## Resource Manager

A panel for creating and managing SQL scripts stored in the server file system and organized by Private or Shared
project. [Learn more](Resource-Manager)

## Server Configuration

The `cloudbeaver.conf` file and runtime settings that define how the server runs. They include database connections,
authentication settings, and resource quotas. [Learn more](Server-configuration)

## Server database

The internal database that stores system data, including users, access control data, and query history. It is separate
from the databases users connect to. [Learn more](Server-Database)

## Session Manager

A list of active database sessions with controls for searching and terminating them when supported by the
database. [Learn more](Session-Manager)

## Shared project

A project that authorized users and teams can access. Administrators store scripts that these users can see, open, and
run. [Learn more](Resource-Manager)

## Shared connection

A connection in a shared project that is available to multiple users or teams. Administrators manage access through the
project. [Learn more](Create-Connection#private-and-shared-connections)

## SQL Editor

An editor for writing, running, saving, and reusing SQL queries and scripts. Query results open in Data Editor
tabs. [Learn more](SQL-Editor)

## Team

A group of users used to manage access and permissions. Teams control access to databases and can be linked to external
identity providers to assign users automatically during login. [Learn more](Teams)

## User

An account used to sign in. Users can be created locally or provisioned through an external identity provider and
receive access through teams and permissions. [Learn more](Users)

## Visual Query Builder

A graphical editor for creating SQL queries without writing SQL. Users can also view the query
results. [Learn more](Visual-Query-Builder)

## Workspace

The location where configuration and other application files are stored. It contains scripts and drivers and can use the
local file system or cloud object storage. [Learn more](Workspace-Location)