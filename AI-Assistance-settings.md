<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [OpenAI](#openai)
- [Azure AI](#azure-ai)
- [Google Gemini](#google-gemini)
- [Ollama](#ollama)
- [GitHub Copilot](#github-copilot)
- [Anthropic Claude](#anthropic-claude)
- [Preferences](#preferences)
- [Disabling AI features](#disabling-ai-features)
<!-- END doctoc -->

To use the AI assistance in CloudBeaver, you’ll need to complete a few setup steps. This article explains how to add
your service credentials, and adjust specific settings for your AI service.

Use the **Engine** dropdown menu to switch between supported providers:

- **OpenAI**
- **Azure OpenAI**
- **Gemini**
- **Ollama**
- **GitHub Copilot**
- **Anthropic Claude**

To get started, follow this guide to add your service keys and configure settings specific to the AI service you’re
using:

## OpenAI

1. Sign up on the [OpenAI platform](https://openai.com/api/).
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.
3. Insert this key into CloudBeaver's **Engine Settings**.
4. Choose the model.
5. Save changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

## Azure AI

1. Sign up on the [Azure platform](https://azure.microsoft.com/en-us/free/).
2. Navigate to the [Azure Portal](https://portal.azure.com/) and create a new AI service under the AI + Machine Learning section.
3. Generate and copy the credentials for the newly created service.
4. Insert these credentials into CloudBeaver's **Engine Settings**.
5. Save changes.

## Google Gemini

1. Sign up on the [Google Cloud Platform](https://cloud.google.com/).
2. Navigate to the [Google Cloud Console](https://console.cloud.google.com/) and create a new project.
3. Enable the Gemini API for your project by searching for the Gemini API in the marketplace and clicking **Enable**.
4. Create credentials for your project by navigating to the **Credentials** page under **APIs & Services**. Choose **Create credentials** and select the appropriate type for your Gemini integration.
5. Insert these credentials into CloudBeaver's **Engine Settings**.
6. Save changes.

> **Note**: Google Gemini services are subject to regional availability. Check the list of [available regions](https://ai.google.dev/available_regions) to ensure access in your area.

## Ollama

Ensure that Ollama is already installed and running on a server. You will need the host address where Ollama is
installed to proceed.

1. Specify the host address of your Ollama server in the **Hostname** field, ensuring it follows the format `http://host:port`.
2. Insert the **Model**, **Context Size**, and **Temperature** you need for your integration.
3. Save changes.

## GitHub Copilot

1. Sign in to your [GitHub account](https://github.com/)
2. Go to the [GitHub Copilot page](https://github.com/features/copilot) and activate a free trial or subscription
3. Get your Copilot access token
4. Paste the token into CloudBeaver's Engine Settings
5. Choose the model
6. Save changes

## Anthropic Claude

1. Sign up on the [Anthropic Console](https://console.anthropic.com/).
2. Navigate to the [Dashboard](https://console.anthropic.com/dashboard) and generate a new API key.
3. In CloudBeaver, go to [Engine Settings](#preferences) and insert this key into the **API token** field.
4. Choose the model.
5. Apply the changes.

## Preferences

For configuring specific settings, navigate to **Settings -> Administration -> AI Settings -> Engine settings**.

| Setting                            | Description                                                                                                                                                                                                |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|                                                                                                                                                                                                                                                          
| **API token**                      | Input your secret key from the OpenAI platform.                                                                                                                                                            |
| **Model**                          | Choose the AI model.                                                                                                                                                                                       |
| **Temperature**                    | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         |
| **Write GPT queries to debug log** | Logs your AI requests. These entries go to the server log.                                                                                                                                                 |
| **Endpoint**                       | Configure a custom endpoint URL for Azure OpenAPI interactions.                                                                                                                                            |
| **API version**                    | Select the version of the API you wish to use.                                                                                                                                                             |
| **Deployment**                     | Specify the deployment name chosen during model deployment.                                                                                                                                                |
| **Context window size**            | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |
| **Enable thinking mode**           | Increases the answer quality by letting the AI reason more deeply, but slows down the response time.                                                                                                       |

> **Note**: The availability of these settings may vary depending on the service you are using.

## Disabling AI features

To hide the **AI chat** icon in the **SQL Editor** and disable **AI commands** in the **SQL Editor**:

1. Navigate to **Administration -> Server Configuration -> Services section**.
2. Deselect **AI option**.