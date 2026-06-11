<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [AWS](AWS-Overview) editions only.
<!-- START doctoc -->
#### Table of contents
- [Privacy policy](#privacy-policy)
<!-- END doctoc -->

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI features.

To enable AI features capabilities, metadata such as table and column names from the current database schema are
transmitted to third-party AI services. This step is crucial for accurately translating user requests into SQL queries.

- **No table data**: Only metadata like table and column names are shared with AI provider. Actual table data is not
  transmitted.
- **Log transparency**: The entire request can be logged for your review. To enable this, navigate to **AI Settings tab**
  and check the **Write AI queries to debug log** option.

## Privacy policy

In addition to these general principles, each AI provider applies its own privacy policy:

| Provider             | Privacy policy                                                                                                                                                        |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **OpenAI**           | Requests are processed under the [OpenAI privacy policy](https://openai.com/policies/privacy-policy).                                                                 |
| **GitHub Copilot**   | Copilot follows the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).                                     |
| **Azure OpenAI**     | Operates under its own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended to review their terms.      |
| **Google Gemini**    | Data is handled according to [Gemini privacy measures](https://ai.google.dev/terms).                                                                                  |
| **Ollama**           | Ollama follows a local-first design: all AI processing happens on your machine, and prompts, code, or documents never leave your computer.                            |
| **Anthropic Claude** | Requests are processed according to [Anthropic’s privacy policy](https://www.anthropic.com/legal/privacy). Review their terms to understand how your data is handled. |