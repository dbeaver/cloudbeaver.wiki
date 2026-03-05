<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Integration options](#integration-options)
  - [GraphQL API](#graphql-api)
  - [MCP server](#mcp-server)
  - [JDBC driver](#jdbc-driver)
<!-- END doctoc -->


## Integration options

CloudBeaver supports several ways to integrate with external tools and automate workflows.

### GraphQL API

Use GraphQL to interact with the server using flexible queries and mutations.
Supports operations like user and session management, SQL execution, and more.

> Learn more about [GraphQL API](GraphQL-API-overview)


### MCP server

Run CloudBeaver as a Model Context Protocol - MCP - server to let AI clients execute database operations through a
secure endpoint.

Supports schema inspection, metadata retrieval, and SQL execution for a selected datasource.

> Learn more about [MCP server](Model-Context-Protocol-Server)

### JDBC driver

Use the DBeaver Proxy Driver to let third-party tools connect to databases managed in CloudBeaver.

> Learn more about the [JDBC driver](DBeaver-Proxy-driver)