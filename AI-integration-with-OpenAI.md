<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [Model settings](#model-settings)
<!-- END doctoc -->

To use OpenAI as an AI provider in CloudBeaver, configure it as follows:

1. As an administrator, sign up on the [OpenAI platform](https://openai.com/api/).
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.
3. Insert this key into CloudBeaver's **Model Settings**.
4. Choose the model.
5. Save changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

## Model settings

| Setting                           | Description                                                                                                                                                                                                | Default                    |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|                                                                                                                                                                                                                                                          
| **API token**                     | Input your secret key from the OpenAI platform.                                                                                                                                                            |                            |
| **Endpoint**                      | The address where requests to the AI service are sent. Normally this is filled automatically for the selected provider. Change it only if you use a custom endpoint.                                       | https://api.openai.com/v1/ |
| **Model**                         | Choose the AI model.                                                                                                                                                                                       | `gpt-4o`                   |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         | `0.0`                      |
| **Write AI queries to debug log** | Logs your AI requests. These entries go to the server log.                                                                                                                                                 | false                      |
| **Context window size**           | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. | `12800`                    |