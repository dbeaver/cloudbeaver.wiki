<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Use a ChatGPT account subscription](#use-a-chatgpt-account-subscription)
- [Model settings](#model-settings)
<!-- END doctoc -->


To use OpenAI as an AI provider in CloudBeaver, configure it as follows:

1. As an administrator, sign up on the [OpenAI platform](https://openai.com/api/).
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.
3. In CloudBeaver, go to **AI Settings -> Profiles**, click **Create new profile**, and choose **OpenAI** as the engine.
4. Insert this key into the **API token** field.
5. Choose the model.
6. Save changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

## Use a ChatGPT account subscription

1. As an administrator, [create an AI profile](AI-Assistance-settings#ai-profiles) for OpenAI with **User** scope,
   choose the model, and save it.
2. As a user, open **User Profile -> AI profiles** and select this profile.
3. Select **ChatGPT account** as the login method and click **Connect account**.
4. Open the provider verification link shown in the dialog and enter the displayed code to authorize your account.

## Model settings

| Setting                           | Description                                                                                                                                                                                                | Default                    |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|                                                                                                                                                                                                                                                          
| **API token**                     | Enter your secret key from the OpenAI platform.                                                                                                                                                            |                            |
| **API base URL**                  | The address where requests to the AI service are sent. Normally this is filled automatically for the selected provider. Change it only if you use a custom endpoint.                                       | https://api.openai.com/v1/ |
| **Model**                         | Choose the AI model.                                                                                                                                                                                       | `gpt-4o`                   |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         | `0.0`                      |
| **Request timeout (sec)**         | Set the maximum time to wait for a response from the AI provider.                                                                                                                                          | `30`                       |
| **Write AI queries to debug log** | Logs your AI requests. These entries go to the server log.                                                                                                                                                 | false                      |
| **Context window size**           | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. | `12800`                    |