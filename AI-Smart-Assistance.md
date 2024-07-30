<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Understanding the AI integration in CloudBeaver](#understanding-the-ai-integration-in-cloudbeaver)
  - [Initial setup](#initial-setup)
  - [Data privacy](#data-privacy)
- [AI settings and customization](#ai-settings-and-customization)
    - [Credentials for OpenAI](#credentials-for-openai)
    - [Credentials for Azure AI](#credentials-for-azure-ai)
    - [Credentials for Google Gemini](#credentials-for-google-gemini)
    - [Credentials for Ollama](#credentials-for-ollama)
  - [Preferences](#preferences)
  - [AI smart completion usage](#ai-smart-completion-usage)
    - [Accessing prompts history](#accessing-prompts-history)
  - [Disabling AI features](#disabling-ai-features)
- [Best practices for question formulation](#best-practices-for-question-formulation)
<!-- END doctoc -->

CloudBeaver offers the ability to construct SQL queries using natural language through **AI smart completion** feature.
This capability is achieved through integrations with
OpenAI's [GPT language model](https://platform.openai.com/docs/models/), [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service), [Google Gemini](https://gemini.google.com/)
and [Ollama](https://ollama.com/).

> **Note**: CloudBeaver is not affiliated with OpenAI. Integration is achieved through the public API.
> - To utilize this feature, register with OpenAI and obtain a secret key.

### Understanding the AI integration in CloudBeaver

With the **AI smart completion** feature, you can type queries in natural language and CloudBeaver will convert them into SQL
statements. This tool simplifies writing complex queries by interpreting your input and automatically generating the
correct SQL code.

#### Initial setup

To activate the AI features in CloudBeaver, configure the API token:

1. Navigate to **Settings -> Administration -> Server Configuration**

2. Ensure the **AI** option is activated.

3. Navigate to **AI Settings tab** -> **Choose an engine**

4. Insert [credentials](#ai-settings-and-customization).

5. Save the changes.

For instructions on utilizing the AI features, visit the [AI Smart completion usage](#ai-smart-completion-usage) section.

![AI Settings](https://github.com/dbeaver/cloudbeaver/wiki/images/ai/ai-settings-administration.png)

#### Data privacy

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI features.

To enable AI features capabilities, metadata such as table and column names from the current database schema are
transmitted to third-party AI services. This step is crucial for accurately translating user requests into SQL queries.

- **No table data**: Only metadata like table and column names are shared with OpenAI. Actual table data is not
  transmitted.
- **Log transparency**: The entire request can be logged for your review. To enable this, navigate to **AI Settings tab**
  and check the **Write GPT queries to debug log** option.
- **Azure OpenAI privacy**: If you use Azure OpenAI, be aware that it operates under its
  own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended
  to review their terms before using.
- **Google Gemini privacy**: When utilizing Google Gemini, it is important to understand the specific
  data [privacy measures](https://www.gemini.com/legal/privacy-policy).

### AI settings and customization

To utilize the AI-enhanced functionalities within CloudBeaver, certain configurations and setup processes are required. This
section offers a comprehensive guide on initial setup and customization options
to tailor the AI integration according to specific preferences.

##### Credentials for OpenAI

1. Sign up on the [OpenAI platform](https://openai.com/api/).

2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.

3. Insert this key into CloudBeaver's **Engine Settings**.

Here is a list of the currently supported models:

- **gpt-3.5-turbo-16k**.
- **gpt-3.5-turbo** (recommended for SQL).
- **gpt-3.5-turbo-instruct**.
- **gpt-4**.
- **gpt-4-turbo**.
- **gpt-4o**.

##### Credentials for Azure AI

1. Sign up on the [Azure platform](https://azure.microsoft.com/en-us/free/).

2. Navigate to the [Azure Portal](https://portal.azure.com/) and create a new AI service under the AI + Machine Learning
   section.

3. Generate and copy the credentials for the newly created service.

4. Insert these credentials into ClouBeaver's **Engine Settings**.

##### Credentials for Google Gemini

1. Sign up on the [Google Cloud Platform](https://cloud.google.com/).

2. Navigate to the [Google Cloud Console](https://console.cloud.google.com/) and create a new project.

3. Enable the Gemini API for your project by searching for the Gemini API in the marketplace and clicking **Enable**.

4. Create credentials for your project by navigating to the **Credentials** page under **APIs & Services**. Choose 
   **Create credentials** and select the appropriate type for your Gemini integration.

5. Insert these credentials into ClouBeaver's **Engine Settings**.

##### Credentials for Ollama

Ensure that Ollama is already installed and running on a server. You will need the host address where Ollama is
installed to proceed.

1. Specify the host address of your Ollama server in the **Hostname** field, ensuring it follows the
   format `http://host:port`.
2. Insert the **Model**, **Context Size**, and **Temperature** you need for your integration.

#### Preferences

For specific requirements or troubleshooting, you might want to adjust some of the following settings:

- Navigate to **Settings -> Administration -> AI Settings -> Engine settings** to access these settings.

| Setting                             | Description                                                                                                                                        |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|                                                                                                                                                                                                                                                          
| **API token**                       | Input your secret key from the OpenAI platform.                                                                                                    |
| **Model**                           | Choose the AI model (recommended: **gpt-3.5-turbo** for SQL).                                                                                      |
| **Temperature**                     | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results. |
| **Write GPT queries to debug log**  | Logs your AI requests.                                                                                                                             |

There is also an option to switch the **Engine** from OpenAI to Azure OpenAI, Gemini and Ollama. These services provide a set of distinct
settings:

| Setting          | Description                                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Endpoint**     | Configure a custom endpoint URL for Azure OpenAPI interactions.                                                                                                                                            |
| **API version**  | Select the version of the API you wish to use.                                                                                                                                                             |
| **Deployment**   | Specify the deployment name chosen during model deployment.                                                                                                                                                |
| **Context size** | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |

#### AI smart completion usage

To interact with databases using the **AI Smart completion** feature:

1. Launch the **SQL Editor**.

2.  Click on the **AI smart completion** icon ![](images/ai/ai_smart_assistance_10.png)located in the left toolbar of the **SQL Editor**. 

![AI Settings](https://github.com/dbeaver/cloudbeaver/wiki/images/ai/ai-sql-editor-trigger.png)

3.  Input your natural language request in the **AI smart completion** window.

4.  Click **Translate** to obtain the SQL query.

![AI Settings](https://github.com/dbeaver/cloudbeaver/wiki/images/ai/ai-sql-editor-prompt-dialog.png)

##### Accessing prompts history

Prompts history allows you to review previous prompts in the scope of the session for the chosen tab.

#### Disabling AI features

To hide the **AI smart completion** icon in the SQL Editor:

- Navigate to **Administration page** -> **Server Configuration tab** -> **Services section**.
- Deselect **AI option**.

### Best practices for question formulation

When using AI to generate SQL queries, it's essential to provide clear and specific input. Here's how to optimize
your questions:

- **Language**: While AI supports multiple languages, it's recommended to use English for best results.
- **Database knowledge**: Familiarity with your database structure enhances the accuracy of generated queries.
- **Explicit details**: If you know certain tables or columns that should be part of the query, include them in your
  request for better accuracy.

For instance, if you're using the CloudBeaver sample SQLite database, you might phrase your request
as:

Example 1: "List all customers from Italy"

Resulting SQL:

```SQL
SELECT *
FROM customers
WHERE country = 'Italy';
```

Example 2: "montre les clients de France"

```SQL
SELECT *
FROM customer
WHERE country = 'France';
```

Example 3: "show customers who purchased blues tracks, use joins"

```SQL
SELECT c.FirstName, c.LastName, t.Name, g.Name
FROM Customer c
         JOIN Invoice i ON c.CustomerId = i.CustomerId
         JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
         JOIN Track t ON il.TrackId = t.TrackId
         JOIN Genre g ON t.GenreId = g.GenreId
WHERE g.Name = 'Blues'
ORDER BY c.LastName, c.FirstName;
```

Example 4: "get names of customers who purchased blues tracks, use joins"

```SQL
SELECT DISTINCT c.FirstName, c.LastName
FROM Customer c
         JOIN Invoice i ON c.CustomerId = i.CustomerId
         JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
         JOIN Track t ON il.TrackId = t.TrackId
         JOIN Genre g ON t.GenreId = g.GenreId
WHERE g.Name = 'Blues';
```