<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [AI Assistant setup](#ai-assistant-setup)
- [AI profiles](#ai-profiles)
  - [Manage credentials for a user profile](#manage-credentials-for-a-user-profile)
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
provider and its own settings.

> **Note**: Only administrators can create, edit, or delete profiles. Users can select a profile and manage their own
> API token for user profiles.

![](images/ai/ai-profiles.png)

- Select **Create new profile** to add one. Select an **Engine**, enter a **Profile name**, and choose a **Profile scope**:

    - **Global** is the default. Enter the administrator-managed API token and select a model. All users share the
      profile credentials.
    - **User**. The administrator defines the engine, model, and shared settings but doesn't add the API token. Each user
      adds their own.

### Manage credentials for a user profile

<!-- version 26.3 -->

Saved credentials are accessible only to the current user. Users can add, replace, or reset their API token from either
location:

- Open **User Profile -> AI profiles**, select a user profile, and enter or reset the token.

    ![](images/ai/ai-user-profile.png)

- In **AI Chat**, open **Configure AI context** ![](images/icons/change-scope-button.png), then select a user profile or its edit action. For information on
  selecting profiles in AI Chat, see [Active configuration](AI-chat#active-configuration).

> **Note**: The model is set by the administrator and can't be changed by users.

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