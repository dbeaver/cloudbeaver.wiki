<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [AI Assistant setup](#ai-assistant-setup)
- [AI profiles](#ai-profiles)
  - [Default profile](#default-profile)
- [Language](#language)
- [Disable AI Assistant](#disable-ai-assistant)
<!-- END doctoc -->


Use this page to configure the general behavior of AI in CloudBeaver.

## AI Assistant setup

To activate the AI features in CloudBeaver:

1. Navigate to **Settings -> Administration -> Server Configuration**
2. Enable the **AI Integration** option
3. Navigate to **AI Settings -> Profiles** tab
4. Create a profile for one of the supported providers - see [AI profiles](#ai-profiles):

    - [OpenAI](AI-integration-with-OpenAI)
    - [GitHub Copilot](AI-integration-with-GitHub-Copilot)
    - [Azure OpenAI](AI-integration-with-Azure-OpenAI) ![](images/commercial.png 'Available only in PRO')
    - [Google Gemini](AI-integration-with-Google-Gemini) ![](images/commercial.png 'Available only in PRO')
    - [Ollama](AI-integration-with-Ollama) ![](images/commercial.png 'Available only in PRO')
    - [Anthropic Claude](AI-integration-with-Anthropic-Claude) ![](images/commercial.png 'Available only in PRO')
    - [Amazon Bedrock](AI-integration-with-Amazon-Bedrock) ![](images/commercial.png 'Available only in PRO')
    - [Grok](AI-integration-with-Grok) ![](images/commercial.png 'Available only in PRO')
   
    ![](images/ai/ai-settings-administration.png)

5. Open the context menu for the connection where you want to use AI and select **Edit Connection**.
6. Open the **AI** tab, enable **Transfer information to AI Vendor** and click **Save**.

    ![](images/ai/transfer-information-to-ai-vendor.png)

## AI profiles

<!-- version 26.2 -->

The **AI Settings -> Profiles** tab manages AI configurations as **profiles**. Each profile pairs a name with one
provider and its own settings, so you can keep several configurations side by side - for example, two OpenAI profiles
with different models or keys.

> **Note**: Only administrators can create, edit, or delete profiles. Regular users can only pick which profile
> [responds in a conversation](AI-chat#active-configuration).

![](images/ai/ai-profiles.png)

- Click **Create new profile** to add one: pick an **Engine**, then set its **Profile name** and, once you pick an
  engine, its **Model** and any provider-specific properties.
- Click **Refresh** to reload the profiles list.
- Select one or more profiles and click **Delete** to remove them.

> The default profile is marked with a badge in the list. To change it, see [Default profile](#default-profile).

### Default profile

Choose which profile AI features use by default.

1. Open the **AI Settings -> Default profile** dropdown
2. Select a profile

The default profile appears with a badge in the profiles list. AI Chat uses it for new conversations unless you
[switch it](AI-chat#active-configuration) for a specific conversation.

## Language

Choose the language for AI responses. This affects the language used in answers, explanations, and code comments.

To configure the language:

1. Open the **AI Settings -> Language** dropdown
2. Select the language you want the AI to respond in.

> **Note**: The selected language applies to all AI interactions unless the provider or prompt explicitly overrides it.

## Disable AI Assistant

To disable AI Assistant features:

1. Navigate to **Settings -> Administration -> Server Configuration -> Services section**
2. Deselect **AI Integration** option
3. Save changes