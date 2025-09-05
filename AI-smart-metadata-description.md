<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Describe an object](#describe-an-object)
<!-- END doctoc -->

The **Describe Object with AI** command helps you quickly understand the purpose of a table, view, or another object.
It uses AI to generate a short, human-readable description based on object metadata.

![](images/ai/ai-describe-db-object.png)

## Describe an object

To use the Metadata description:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistant.
2. Open the [Database Navigator](Database-Navigator) or [Properties Editor](Properties-Editor).
3. Click the cell context menu (three-bar icon) next to a supported object:

      - Schemas
      - Tables
      - Views
      - Indexes
      - Triggers
      - Procedures

4. Select **Describe object with AI** from the context menu.
5. In the [AI chat](AI-chat) window that opens you will see a short description. You can continue
   the conversation, ask follow-up questions, and iterate on the query with help from the LLM.