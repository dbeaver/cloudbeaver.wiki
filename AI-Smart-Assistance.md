<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported providers](#supported-providers)
- [AI Assistant features](#ai-assistant-features)
  - [Chat](#chat)
  - [Use tools and MCP](#use-tools-and-mcp)
  - [Work with SQL](#work-with-sql)
  - [Work with objects](#work-with-objects)
  - [Best practices for prompt formulation](#best-practices-for-prompt-formulation)
- [Disable AI Assistant](#disable-ai-assistant)
- [Data privacy](#data-privacy)
<!-- END doctoc -->

CloudBeaver provides AI powered features for working with databases in natural language, using popular providers. It can 
[answer questions](AI-chat), [troubleshoot errors](AI-error-explanation), or [explore database objects](AI-smart-metadata-description). 

## Supported providers

AI Assistant in CloudBeaver works with several AI providers.

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Ollama](AI-integration-with-Ollama)
- [Azure OpenAI](AI-integration-with-Azure-OpenAI) ![](images/commercial.png 'Available only in PRO')
- [Google Gemini](AI-integration-with-Google-Gemini) ![](images/commercial.png 'Available only in PRO')
- [Ollama](AI-integration-with-Ollama)
- [Anthropic Claude](AI-integration-with-Anthropic-Claude) ![](images/commercial.png 'Available only in PRO')
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock) ![](images/commercial.png 'Available only in PRO')
- [Grok](AI-integration-with-Grok) ![](images/commercial.png 'Available only in PRO')
- [DeepSeek](AI-integration-with-DeepSeek) ![](images/commercial.png 'Available only in PRO')

CloudBeaver isn’t affiliated with these providers. Integration with AI
assistance is achieved through the public APIs. To use AI Assistant, register with the respective service provider and
[get a secret key](AI-Assistance-settings).

> **Important**: Some paid AI provider plans don’t allow access for use in third-party applications. Make sure your
> subscription includes this capability before connecting.

## AI Assistant features

### Chat

- [AI Chat](AI-chat). Chat naturally with AI to ask questions and get queries.

### Use tools and MCP
<!-- version 26.1 -->

- [AI tools](AI-Tools-and-MCP). Let AI open tools, launch wizards, and perform guided actions inside CloudBeaver.
- [Model Context Protocol server](Model-Context-Protocol-Server). Let external AI clients use database tools through
  CloudBeaver.

### Work with SQL

- [Explain query](AI-query-explanation). Run AI to explain what a query does in plain
  language.
- [Explain SQL execution plan](Query-Execution-Plan). Use AI to analyze query performance, identify bottlenecks, and get
  optimization hints.
- [Fix SQL errors](AI-error-explanation). See what went
  wrong and how to fix a failed query.
- [AI command](AI-command). Run AI command directly in the SQL Editor. Type command like  
  `@ai show films in which Grace Mostel starred`, and let AI generate the SQL for you.

### Work with objects

- [Describe object with AI](AI-smart-metadata-description). Let AI describe the purpose
  of a table, view, or other object.

### Best practices for prompt formulation

Follow these guidelines to get the most accurate results from AI:

- **Use English**: While AI supports multiple languages, English usually gives the best results.
- **Know your database**: The better you know your tables, columns, and relationships, the more accurate the generated queries.
- **Be specific**: Include table and column names when possible to help AI produce precise queries.
- **Provide full context**: Instead of refining step by step, write a complete, well-structured prompt that clearly describes your goal.

## Disable AI Assistant  

Learn more about [disabling AI Assistant](AI-Assistance-settings#disable-ai-assistant).

## Data privacy

CloudBeaver protect your data and privacy with strict safeguards. AI Assistant works with the minimum information
required, and all processing follows provider privacy policies.

> Learn more in [Data privacy](AI-Assistance-and-Data-Privacy).