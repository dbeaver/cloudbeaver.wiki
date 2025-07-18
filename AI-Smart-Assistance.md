<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
  - [Ai assistant setup](#ai-assistant-setup)
- [AI assistant features](#ai-assistant-features)
  - [Data privacy](#data-privacy)
- [Disable AI assistance](#disable-ai-assistance)
<!-- END doctoc -->

### Overview

CloudBeaver offers the ability to construct SQL queries using natural language with **AI smart completion** and **AI Chat**. This capability is powered by integrations with the following AI services:  

- **OpenAI** ([GPT language model](https://platform.openai.com/docs/models/))
- **GitHub Copilot** ([Copilot](https://github.com/features/copilot))
- **Azure OpenAI** ([Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service))
- **Google Gemini** ([Gemini](https://gemini.google.com/))
- **Ollama** ([Ollama](https://ollama.com/))

CloudBeaver is not affiliated with OpenAI, Microsoft Azure, Google, Ollama or GitHub Copilot. Integration with AI assistance is achieved through the public APIs. To use AI assistance, register with the respective service provider and [get a secret key](AI-Assistance-settings).

> **Important**: Some paid AI provider plans don’t allow access for use in third-party applications. Make sure your subscription includes this capability before connecting.

#### Ai assistant setup

To activate the AI features in CloudBeaver, configure the API token:

1. Navigate to **Settings -> Administration -> Server Configuration**
2. Ensure the **AI** option is activated.
3. Navigate to **AI Settings tab -> Choose an engine**
4. Insert [credentials](AI-Assistance-settings).
5. Save the changes.

![](images/ai/ai-settings-administration.png)

### AI assistant features

- [**AI smart completion**](AI-smart-completion). ![](images/commercial.png) Type plain-language queries, and AI converts them into SQL.

- [**AI command**](AI-command). ![](images/commercial.png) Use AI command directly in the SQL Editor. Type commands like
  `@ai show films in which Grace Mostel starred`, and AI wll generate the SQL for you.

> **Best practices for prompt formulation**:
> 
> - **Language**: While AI supports multiple languages, it's recommended to use English for best results.
> - **Database knowledge**: Familiarity with your database structure enhances the accuracy of generated queries.
> - **Iterative refinement**: Start with a general request and refine iteratively. As you provide more specific details, the AI's output will become more relevant.
> - **Explicit details**: If you know certain tables or columns that should be part of the query, include them in your request for better accuracy.

#### Data privacy

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI features.

To enable AI features capabilities, metadata such as table and column names from the current database schema are
transmitted to third-party AI services. This step is crucial for accurately translating user requests into SQL queries.

- **No table data**: Only metadata like table and column names are shared with OpenAI. Actual table data is not
  transmitted.
- **Log transparency**: The entire request can be logged for your review. To enable this, navigate to **AI Settings tab**
  and check the **Write GPT queries to debug log** option.
- **Azure OpenAI privacy**: If you use Azure OpenAI, be aware that it operates under its
  own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended
  to review their terms before using.
- **Google Gemini privacy**: When using Google Gemini, it is important to understand the specific
  data [privacy measures](https://www.gemini.com/legal/privacy-policy).

### Disable AI assistance  

Learn more about [disabling AI assistance](AI-Assistance-settings#disabling-ai-features).