<!-- frontmatter client=Web search.boost=2 -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Enable AI Tools and MCP](#enable-ai-tools-and-mcp)
- [Supported providers](#supported-providers)
- [Supported tools](#supported-tools)
- [External MCP servers](#external-mcp-servers)
<!-- END doctoc -->

CloudBeaver comes with a set of built-in AI tools and can connect to external MCP servers, allowing the
[AI Assistant](AI-Smart-Assistance) to act on your databases instead of only answering with text. Describe what you
need in [AI chat](AI-chat) or an [ai command](AI-command), and the assistant reads the metadata or opens the
editor for you.

[Built-in tools](#supported-tools) ship with CloudBeaver. To add more, connect an [MCP server](#external-mcp-servers) - its
tools appear in the same list.

![](images/ai/ai-tools-settings.png)

> You can find more information about Model Context Protocol (MCP) [here](https://modelcontextprotocol.io/docs/getting-started/intro).

## Enable AI Tools and MCP

1. Navigate to **Settings -> Administration -> Server Configuration**.
2. Enable the **AI Integration** option.
3. Navigate to **AI Settings -> Tools & MCP**.
4. Turn on the switch next to **Tools & MCP** so it shows **Enabled**, and confirm the change in the dialog.

Tools work in [AI chat](AI-chat) and through the [ai command](AI-command).

The separate **AI MCP Server** option lets external AI clients access databases through CloudBeaver.
For information on enabling it, see [Enable MCP server](Model-Context-Protocol-Server#enable-mcp-server).

## Supported providers

AI tools are available only with providers that support tool calling:

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Google Gemini](AI-integration-with-Google-Gemini)
- [Ollama](AI-integration-with-Ollama)
- [Anthropic Claude](AI-integration-with-Anthropic-Claude)
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock)

> If your provider doesn’t support tool calling, AI Assistant will continue to respond with text or SQL
> suggestions as usual. Make sure the model you select supports tool calling.

## Supported tools

| Category                                              | Description                                                                               |
|-------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [Data read actions](Data-Read-Actions)             | Read sample data or metadata for improved context and more accurate suggestions.          |
| [View and editor actions](View-and-Editor-Actions) | Open [Database object editor](Database-Object-Editor) and [SQL Editor](SQL-Editor). |
| [User interaction](User-Interaction-Actions)       | Ask you to clarify an ambiguous request by choosing from a list of options.               |

## External MCP servers

To add an MCP server:

1. Open **Settings -> Administration -> AI Settings -> Tools & MCP**.
2. Select **Create MCP server** to open **New MCP Server**.
3. On the **Options** tab, use **Fields** mode to enter the required **Name** and **Configuration URL**.
4. Select or clear the **Enabled** box as needed.

    ![](images/ai/add-mcp-connection-settings.png)

5. Optionally, open the **Headers** tab and add key-value headers.

    ![](images/ai/add-mcp-headers.png)

6. Select **Create**.

| Setting               | Description                                                                                |
|-----------------------|--------------------------------------------------------------------------------------------|
| **Mode**              | **Fields** - fill in settings using form fields. **JSON** - paste a raw JSON configuration |
| **Name**              | Required server name                                                                       |
| **Configuration URL** | Required server endpoint URL                                                               |
| **Enabled**           | Enable or disable the server                                                               |
| **Headers**           | Optional key-value headers to include in requests                                          |

Each server shows its connection status, enabled state, and the number of available tools.