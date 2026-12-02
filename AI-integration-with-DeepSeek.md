<!-- frontmatter client=Web status=new -->
<!-- META products: [EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Use an API token](#use-an-api-token)
- [Model settings](#model-settings)
<!-- END doctoc -->

Configure DeepSeek in CloudBeaver with an administrator-managed API token.

## Use an API token

1. Generate an API key on the [DeepSeek API keys page](https://platform.deepseek.com/api_keys).
2. As an administrator, [create an AI profile](AI-Assistance-settings#ai-profiles) with **DeepSeek** as the engine
   and **Global** scope.
3. Enter the key in **API Token**.
4. Save changes.

## Model settings

| Setting                           | Description                                    | Default                    |
|-----------------------------------|------------------------------------------------|----------------------------|
| **API Token**                     | Enter your DeepSeek API key (required)         |                            |
| **API base URL**                  | Set the DeepSeek API base URL (required)       | `https://api.deepseek.com` |
| **Temperature**                   | Set the randomness of model responses          |                            |
| **Context window size**           | Set the number of tokens available for context |                            |
| **Write AI queries to debug log** | Log AI queries for debugging                   | Off                        |
| **Request timeout (sec)**         | Set the request timeout in seconds             | `30`                       |