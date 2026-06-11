<!-- frontmatter client=Web search.boost=2 status=new -->
<!-- META products: [EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Enable AI tools](#enable-ai-tools)
- [Supported providers](#supported-providers)
- [Internal tools](#internal-tools)
- [MCP servers](#mcp-servers)
<!-- END doctoc -->

> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- version 26.1 -->

CloudBeaver ships with a set of AI tools that the [AI Assistant](AI-Smart-Assistance) can call directly. You
get built-in tools for tasks like data transfer, metadata reads, and editor control, and you can connect external MCP
servers.

![](images/ai/ai-tools-settings.png)

> You can find more information about Model Context Protocol (MCP) [here](https://modelcontextprotocol.io/docs/getting-started/intro).

## Enable AI tools

1. Navigate to **Settings -> Administration -> Server Configuration**
2. Enable the **AI Integration** option
3. Navigate to **AI Settings -> Tools & MCP**
4. Select **Enable Tools and MCP**.

Tools work in [AI chat](AI-chat) and through the [ai command](AI-command).

> **Note**: If tools are disabled, the assistant falls back to standard text responses.

## Supported providers

AI tools are available only with providers that support tool calling:

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Google Gemini](AI-integration-with-Google-Gemini)
- [Anthropic Claude](AI-integration-with-Anthropic-Claude)
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock)

> If your provider doesn’t support tool calling, AI Assistant will continue to respond with text or SQL
> suggestions as usual. Make sure the model you select supports tool calling.

## Internal tools

| Category                                              | Description                                                                               |
|-------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [Data read actions](Data-Read-Actions)             | Read sample data or metadata for improved context and more accurate suggestions.          |
| [View and editor actions](View-and-Editor-Actions) | Open [Database object editor](Database-Object-Editor) and [SQL Editor](SQL-Editor). |

## MCP servers

To add an MCP server:

1. Open **Settings -> Administration -> AI Settings -> Tools & MCP**
2. Click **+ Add**
3. Fill in the connection settings

    ![](images/ai/add-mcp-connection-settings.png)

4. Fill in the headers and click **Create**

    ![](images/ai/add-mcp-headers.png)

| Setting               | Description                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------|
| **Mode**              | **Fields** - fill in settings using form fields. **JSON** - paste a raw JSON configuration. |
| **Name**              | A display name for the server.                                                              |
| **Configuration URL** | The server endpoint.                                                                        |
| **Headers**           | Optional key-value headers to include in requests.                                          |

Each server shows its connection status, enabled state, and the number of available tools.