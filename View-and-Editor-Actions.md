<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
<!-- version 26.1 -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
<!-- END doctoc -->

AI view and editor actions help you navigate the CloudBeaver interface through natural language. When your request
describes an action, CloudBeaver opens the editor or view that matches what you asked.

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that describes the view, editor, or panel you want to open or close

    > **Note**: To use an action, make sure it’s turned on in the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp).

3. AI reads your request and opens the matching editor or view in the workspace

## Available actions

Use these actions to open editors, switch views, manage workspace panels, or create new connections. Just describe what
you want in AI chat, and the assistant performs the action for you.

| Action                      | What it does                                                                                    | Example                                                                  |
|-----------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Open database object editor | Provides a link to open a [Database object editor](Database-Object-Editor) for a table/view. | `"open orders data editor"`                                              |
| Open SQL Editor             | Provides a link to open a new [SQL Editor](SQL-Editor) tab.                                  | `"open sql editor for sales"`                                            |