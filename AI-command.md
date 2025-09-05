<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Using AI command](#using-ai-command)
<!-- END doctoc -->

The AI command lets you run natural language requests directly in the SQL Editor. Just type `@ai` with your question,
and CloudBeaver will generate and execute the SQL for you.

## Using AI command

To use the **AI command**:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistant.
2. Open the [**SQL Editor**](SQL-Editor).
3. Type your request using the `@ai` command.

    > **Example**: `@ai show all customers with invoices in the last month`  

4. Execute the AI command. The results will appear in the [**Result**](SQL-Editor#results-panel) panel.

> **Warning**: The query isn’t shown before execution, so changes to the database (including deletes) may run without
> you seeing the command first. The query appears in the [log viewer](Log-Viewer) only after execution. If you want to
> preview queries, use [chat](AI-chat). The AI command is for those who prefer not to see them.