<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Authentication](#authentication)
- [API documentation](#api-documentation)
- [Console](#console)
- [CLI](#cli)
- [Audit logging](#audit-logging)
- [Examples](#examples)
<!-- END doctoc -->


CloudBeaver offers a powerful web API through the GraphQL protocol, enabling advanced server interactions and data
manipulation.

## Authentication

GraphQL API uses tokens for authentication.

> See [how to get and use a token](Generate-API-access-token).

## API documentation

For a full list of available queries, mutations, and types, see the [GraphQL API documentation](https://dbeaver.com/docs/cloudbeaver/graphql-api-reference/).

## Console

The built-in GraphQL console lets you explore the schema, run queries, and test interactions directly in the browser.  

> Read more about [GraphQL console](Server-API-explorer).

## CLI

Use the built-in server CLI to run a single GraphQL operation from a file - perfect for automation, CI/CD, or headless
environments.

> Read more about [running GraphQL with the CLI](Run-GraphQL-requests-from-CLI).

## Audit logging

For monitoring API activity, you can use the Audit logging panel. When enabled, it records API requests and stores
information about the user, timestamp, endpoint, IP address, and execution result.

> For details, see [Audit logging](Audit-Logging).

## Examples

See usage examples in the [cloudbeaver-graphql-examples](https://github.com/dbeaver/cloudbeaver-graphql-examples)
repository.

You’ll find queries for signing in, connecting to databases, running SQL scripts, and managing sessions.