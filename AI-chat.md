<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [AI Chat configuration](#ai-chat-configuration)
  - [Connection field](#connection-field)
  - [Multiple conversations](#multiple-conversations)
  - [Resetting query context](#resetting-query-context)
  - [Defining the scope](#defining-the-scope)
  - [Active configuration](#active-configuration)
  - [Token usage](#token-usage)
<!-- END doctoc -->


To use the **AI Chat**:

1. [Activate](AI-Assistance-settings#ai-assistant-setup) the AI assistant.
2. Select **AI Chat** from the top [toolbar](CloudBeaver-overview#toolbar).

    - Alternatively, click on the **AI assistant** icon ![](images/ai/ai-smart-completion-button.png) located in the left toolbar
    of the [SQL Editor](SQL-Editor).

3. In the chat window that opens, select a [connection](#connection-field) and, optionally, a [scope](#defining-the-scope).
4. Enter your request in natural language.
5. Press the **Send** icon (![](images/ai/send-icon.png)) to get the SQL translation. You can then choose from the following options:

     | Option         | Icon                                                             | Description                                                            |
     |----------------|------------------------------------------------------------------|------------------------------------------------------------------------|
     | **Execute**    | ![](images/sql_editor/toolbar_buttons/execute-sql-statement.png) | Run the generated SQL query                                            |
     | **Insert**     | ![](images/ai/insert-icon.png)                                   | Open the query in the SQL Editor and continue working with it directly |
     | **Copy query** | ![](images/ai/copy-query-icon.png)                               | Copy the query to your clipboard                                       |
     | **Copy**       | ![](images/ai/copy-icon.png)                                     | Copy the entire AI Chat response to your clipboard                     |

     ![](images/ai/ai-chat-demo.png)

> **Tip**: To stop response generation, select the **Stop** button next to the input field.

## AI Chat configuration

### Connection field

To use a specific connection in **AI Chat**, select the connection from the toolbar at the top of the chat panel.
The selected connection defines which database the AI will use when generating SQL queries.

![](images/ai/ai-connection-field.png)

### Multiple conversations

You can create multiple chats for different connections.

![](images/ai/ai-multiple-conversations.png)

The first chat is created automatically when you open **AI Chat**. Each chat is named based on your first prompt.
Messages related to the same query or object in the same connection are kept together in one conversation.

| Action               | Icon                                           | How to do it                                                                           |
|----------------------|------------------------------------------------|----------------------------------------------------------------------------------------|
| New conversation     | ![](images/ai/new-conversation-button.png)     | Click the icon to start a new conversation                                             |
| Conversation history | ![](images/ai/conversation-history-button.png) | Use the dropdown menu to switch between existing chats                                 |
| Delete a chat        | ![](images/ai/delete-conversation-button.png)  | Select the chat from the **Conversation history** dropdown, then click the delete icon |

> **Important**: Deleted conversations can’t be restored.

### Resetting query context

The AI Chat logs your query history, enabling you to reference and expand on prior inputs. Each new or edited entry
prompts the AI to generate a revised SQL query. To change the query context in **AI Chat** or clear history up to a
specific message, click the Delete message icon (![](images/ai/delete-message.png)) next to the desired message. Deleting a message also removes
it and all messages below it.

### Defining the scope

To improve accuracy, especially in databases with large schemas, you can use the **Scope** field to limit the context to
specific database objects.

1. In the **AI Chat** toolbar, click the **Configure AI context** icon ![](images/ai/change-scope-button.png) to open the context menu.
2. Choose the desired context level:
   
    | Scope option          | Description                                                                         |
    |-----------------------|-------------------------------------------------------------------------------------|
    | **Connection**        | AI considers all schemas within the current database connection                     |
    | **Current Database**  | AI is limited to the currently selected database                                    |
    | **Current Schema**    | AI focuses only on the schema you’re currently using                                |
    | **Custom**            | Lets you define a more specific scope, such as a particular table or set of objects |

### Active configuration

<!-- version 26.2 -->

Each conversation uses the [default AI profile](AI-Assistance-settings#ai-profiles) unless you switch it. To use a
different provider or model just for the current chat:

1. In the **AI Chat** toolbar, click the **Configure AI context** icon ![](images/ai/change-scope-button.png) to open
   the context menu.
2. Under **Active configuration**, pick a profile from the list.

> The switch only applies to the current conversation - it doesn't change the default profile in **AI Settings**.

### Token usage

<!-- version 26.0 -->

When enabled, **AI Chat** shows the total input and output token count for the current conversation.

1. In the **AI Chat** toolbar, click the **Chat settings** button (![](images/settings-button.png)) to open the dropdown menu.
2. Click **Enable metrics**

Token usage appears as `0↑/0↓ Tokens` (input`↑`/output`↓`) below the chat header, and updates after each response.