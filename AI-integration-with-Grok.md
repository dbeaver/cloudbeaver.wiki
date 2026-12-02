<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- START doctoc -->
#### Table of contents
- [Use an xAI account subscription](#use-an-xai-account-subscription)
- [Model settings](#model-settings)
<!-- END doctoc -->

To use Grok as an AI provider in CloudBeaver, configure it as follows:

1. Sign up on the [xAI Console](https://console.x.ai/).
2. Open the [API keys page](https://console.x.ai/team/default/api-keys) and generate a new API key.
3. Insert this key into CloudBeaver's **Model Settings**.
4. Choose the model.
5. Save changes.

## Use an xAI account subscription

1. As an administrator, [create an AI profile](AI-Assistance-settings#ai-profiles) for Grok with **User** scope,
   choose the model, and save it.
2. As a user, open **User Profile -> AI profiles** and select this profile.
3. Select **xAI account** as the login method and click **Connect account**.
4. Open the provider verification link shown in the dialog and enter the displayed code to authorize your account.

## Model settings

| Setting                           | Description                                                                                                                                    | Default               |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| **API token**                     | Input your secret key from the [xAI Console](https://console.x.ai/team/default/api-keys).                                                      |                       |
| **Model**                         | Choose the AI model.                                                                                                                           |                       |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse). Higher temperature can lead to less predictable results.            | `0.0`                 |
| **Context window size**           | Choose a context size that fits your needs. A larger number allows the AI to use more data for better answers but may slow down response time. |                       |
| **Request timeout (sec)**         | Set the maximum time to wait for a response from the AI provider.                                                                              | `30`                  |
| **Write AI queries to debug log** | Logs your AI requests. These entries go to the server log.                                                                                     | false                 |