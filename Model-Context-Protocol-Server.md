<!-- frontmatter client=Web status=new description="Configure Model Context Protocol (MCP) server in CloudBeaver, connect AI tools, and manage MCP integration." te_description="Configure Model Context Protocol (MCP) server in Team Edition, connect AI tools, and manage MCP integration." keywords="MCP, MCP server, Model Context Protocol, Model Context Protocol Server, DBeaver MCP, CloudBeaver MCP, MCP integration, MCP configuration" -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- version 26.0 -->
<!-- START doctoc -->
#### Table of contents
- [Enable MCP server](#enable-mcp-server)
- [Configure an MCP client](#configure-an-mcp-client)
<!-- END doctoc -->

CloudBeaver can run as a Model Context Protocol (MCP) server. This allows external AI clients to execute database
operations through CloudBeaver.

> **What is MCP**
>
> Model Context Protocol (MCP) is an open standard that enables AI applications to interact with external systems in a
> consistent way. Through MCP, AI agents can execute database operations and retrieve results through a standardized
> interface.
>
> For general information about the protocol, see
> the [official documentation](https://modelcontextprotocol.io/docs/getting-started/intro).

The MCP server in CloudBeaver exposes a limited set of database tools. It allows the AI agent to:

- inspect database structure - catalogs, schemas, tables
- retrieve table metadata
- execute SQL and receive results

## Enable MCP server

To activate the MCP server:

1. Navigate to **Settings -> Administration -> Server Configuration**
2. Enable the **AI Integration** and **AI MCP Server** options
3. Open the context menu for the connection where you want to use MCP and select **Edit Connection**.
4. Open the **AI** tab, select the **Enable MCP** checkbox, and click **Save**.

    After you click **Save**, the MCP configuration section appears. It includes:

    - the generated **MCP Endpoint** for the selected connection
    - ready-to-copy `mcp.json` examples for supported MCP clients

        > **Example**:
        > 
        > ```json
        > {
        >   "mcpServers": {
        >     "dbeaver": {
        >       "type": "http",
        >       "url": "https://server-example.com/api/mcp/projects/General/datasources/postgres-jdbc-19b9378f1f8-60bb24cfcd2979a7",
        >       "headers": {
        >         "X-API-Key": "${token}"
        >       }
        >     }
        >   }
        > }
        > ```

        <div></div>

        > **Important**: The MCP endpoint is connection-specific. Each connection has its own endpoint and must be configured
        separately in the client.

    - the **Use OAuth authentication instead of API key** option

        By default, snippets use API token authentication. To use OAuth, select **Use OAuth authentication instead of API key**.
        The generated snippets are updated automatically.

        > **Note**: OAuth support depends on the MCP client. If your client doesn’t support OAuth for MCP servers, use API
        > token authentication instead.

5. If you use API token authentication, [generate an API access token](Generate-API-access-token#how-to-generate-api-token)
   and replace `${token}` with the generated token.

## Configure an MCP client

After you enable MCP for a connection, use the generated configuration snippet to register the server in your MCP
client.

The snippet depends on the selected authentication method:

- with API token authentication, the snippet includes the endpoint and token header
- with OAuth authentication, the client handles authentication through the OAuth flow

Client configuration is performed entirely on the client side. Refer to your client’s documentation for instructions on
adding an MCP server.

| Client             | Reference                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------|
| **Cursor**         | [Cursor documentation](https://cursor.com/docs/context/mcp#installing-mcp-servers)                  |
| **VS Code**        | [VS Code documentation](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)       |
| **Claude code**    | [Claude code documentation](https://code.claude.com/docs/en/mcp)                                    |
| **Claude Desktop** | [Claude Desktop documentation](https://modelcontextprotocol.io/docs/develop/connect-remote-servers) |
| **ZED**            | [ZED documentation](https://zed.dev/docs/ai/mcp)                                                    |

> **Tip**: For other MCP clients, use the generated endpoint URL and adapt the configuration according to the client’s
> documentation.