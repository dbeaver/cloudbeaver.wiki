<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
- [Answer the question](#answer-the-question)
- [Enable user interaction](#enable-user-interaction)
<!-- END doctoc -->

AI user interaction actions let the assistant ask you a question instead of guessing. When your request can be read in
more than one way, AI shows the options right in the chat and waits for your answer.

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that leaves room for more than one answer, such as a table name that matches several tables
3. AI Chat shows a card with the question and the options to pick from.

## Available actions

| Action                              | What it does                                                | Example                              |
|-------------------------------------|-------------------------------------------------------------|--------------------------------------|
| **Ask user to choose an option**    | Asks you to clarify a request by choosing from a list       | `"show me the last 10 orders"`       |

## Answer the question

| Card type       | How to answer                                                                             |
|-----------------|-------------------------------------------------------------------------------------------|
| Single choice   | Click an option, and AI continues with your answer                                        |
| Multiple choice | Click every option you need, then click **Continue**                                      |
| Custom answer   | Type your own answer in the input field, then click **Continue** |

To skip the question, click **Skip question**.

## Enable user interaction

Administrators can control this action in the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp).

1. Open **AI Settings -> Tools & MCP -> DBeaver -> Tools**.
2. Under **User interaction**, enable or disable **Ask user to choose an option**.