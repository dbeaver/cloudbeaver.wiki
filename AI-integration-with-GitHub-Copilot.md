<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [Model settings](#model-settings)
<!-- END doctoc -->

To use GitHub Copilot as an AI provider in CloudBeaver, configure it as follows:

1. As an administrator, sign in to your [GitHub account](https://github.com/)
2. Go to the [GitHub Copilot page](https://github.com/features/copilot) and activate a free trial or subscription
3. Get your Copilot access token
4. Paste the token into CloudBeaver's Model Settings
5. Choose the model
6. Save changes

## Model settings

| Setting                           | Description                                                                                                                                                                                                | default         |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|                                                                                                                                                                                                                                                          
| **Copilot Access token**          | Input your secret key from the OpenAI platform.                                                                                                                                                            |                 |
| **Model**                         | Choose the AI model.                                                                                                                                                                                       | `gpt-3.5-turbo` |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         | `0.0`           |
| **Context window size**           | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. | `16384`         |
| **Write AI queries to debug log** | Logs your AI requests. These entries go to the server log.                                                                                                                                                 | false           |