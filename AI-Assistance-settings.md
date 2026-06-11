<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [AI Assistant setup](#ai-assistant-setup)
  - [Language](#language)
- [Disable AI Assistant](#disable-ai-assistant)
<!-- END doctoc -->

Use this page to configure the general behavior of AI in CloudBeaver.

## AI Assistant setup

To activate the AI features in CloudBeaver:

1. Navigate to **Settings -> Administration -> Server Configuration**
2. Enable the **AI Integration** option
3. Navigate to **AI Settings** tab
4. Use the **Engine** dropdown menu to switch between and set up supported providers:

    - [OpenAI](AI-integration-with-OpenAI)
    - [GitHub Copilot](AI-integration-with-GitHub-Copilot)
    - [Azure OpenAI](AI-integration-with-Azure-OpenAI)
    - [Google Gemini](AI-integration-with-Google-Gemini)
    - [Ollama](AI-integration-with-Ollama)
    - [Anthropic Claude](AI-integration-with-Anthropic-Claude)
    - [Amazon Bedrock](AI-integration-with-Amazon-Bedrock)
   
    ![](images/ai/ai-settings-administration.png)

5. Open the context menu for the connection where you want to use AI and select **Edit Connection**.
6. Open the **AI** tab, enable **Transfer information to AI Vendor** and click **Save**.

    ![](images/ai/transfer-information-to-ai-vendor.png)

### Language

Select the default language for AI responses. The assistant uses this language when generating explanations, SQL
suggestions, and other text-based answers.

To configure the language:

1. Open the **Language** dropdown
2. Select the language you want the AI to respond in.

> **Note**: The selected language applies to all AI interactions unless the provider or prompt explicitly overrides it.

## Disable AI Assistant

To disable AI Assistant features:

1. Navigate to **Settings -> Administration -> Server Configuration -> Services section**
2. Deselect **AI Integration** option
3. Save changes