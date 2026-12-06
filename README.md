# Amazon AI Shopping Assistant

An AI-powered Telegram shopping assistant built with n8n. It understands natural-language shopping requests, searches Amazon India through SerpApi, filters products against the requested constraints, and returns up to five unique recommendations. This is a student portfolio project, not an official Amazon service.

## Features

- Telegram webhook trigger with private text-message validation and greeting handling.
- Google Gemini primary model and Groq fallback, with structured JSON extraction of product, brand, colour, maximum budget, specifications and search keywords.
- Conditional pagination: search up to three pages, stopping once five unique matching ASINs have been collected.
- Product title, brand, colour, specification and positive-price checks; deduplication by ASIN and rating-based sorting.
- n8n Data Table cache with a 30-minute validity window to reduce repeated API calls.
- Direct Amazon search link when no matching products are retrieved.
- Separate error workflow that sends administrator notifications through Telegram.

## Architecture

```mermaid
flowchart TD
    A[Telegram message] --> B[Validate private text message]
    B --> C{Greeting?}
    C -- Yes --> D[Welcome message]
    C -- No --> E[Look up shopping cache]
    E --> F{Valid cache hit?}
    F -- Yes --> G[Send cached results]
    F -- No --> H[Gemini / Groq + structured output]
    H --> I{Product request?}
    I -- No --> J[Welcome / invalid request message]
    I -- Yes --> K[Search page 1 / filter / collect]
    K --> L{At least 5 unique matches?}
    L -- No --> M[Search page 2 / filter / collect]
    M --> N{At least 5 unique matches?}
    N -- No --> O[Search page 3 / filter / collect]
    O --> P{Any matches?}
    P -- No --> Q[No matches / Amazon search link]
    L -- Yes --> R[Split / deduplicate / sort / limit 5]
    N -- Yes --> R
    P -- Yes --> R
    R --> S[Format reply / save cache]
    S --> T[Send Telegram results]
    U[Failed production execution] -.-> V[Error Trigger]
    V --> W[Send admin alert]
```

## Technology stack

| Component | Technology |
|---|---|
| Automation | n8n (exported from version 2.50.7) |
| Interface | Telegram Bot API |
| AI extraction | Google Gemini, Groq |
| Search | SerpApi Amazon Search API |
| Storage | n8n Data Tables |
| Logic | n8n expressions (JavaScript) |
| Local webhook | ngrok HTTPS tunnel |

## Repository contents

```text
amazon-ai-shopping-assistant/
├── README.md
├── .gitignore
├── shopping-assistant.json   # 41 nodes
├── error-handler.json        # 2 nodes
└── screenshots/
    ├── workflow.png
    ├── product-results.png
    ├── no-products.png
    ├── error-handler.png
    └── error-notification.png
```

## Setup and run locally

### 1. Prerequisites

- A running n8n instance with Data Tables, Telegram, and LangChain nodes. The files were exported from n8n 2.50.7; verify node compatibility if using another version.
- Telegram bot token created with [BotFather](https://t.me/BotFather).
- Gemini API key, Groq API key, and SerpApi API key.
- Public HTTPS URL reaching your n8n instance for Telegram webhooks.

If you already have the local npm-based n8n installation on Windows, you can use the following commands. For a fresh installation, follow the [official n8n self-hosting documentation](https://docs.n8n.io/hosting/).

**Terminal 1 — ngrok:**

```powershell
ngrok http 5678
```

**Terminal 2 — PowerShell:**

```powershell
$env:WEBHOOK_URL="https://YOUR-NGROK-DOMAIN/"
$env:N8N_PROXY_HOPS="1"
$env:GENERIC_TIMEZONE="Asia/Kolkata"
n8n.cmd start
```

Replace the domain with your own ngrok HTTPS forwarding URL. For this local setup, keep both terminals, the laptop, and internet connection running. GitHub stores the workflows; it does not run the bot 24/7.

### 2. Import both workflows

Open `http://localhost:5678`. Create a workflow and use the editor menu's Import from File option to import each JSON file. The public copies are intentionally inactive and do not contain credentials. Do not replace a working production workflow without a backup.

### 3. Configure credentials

Create credentials inside n8n, not inside the JSON files. Select them in every relevant node:

| Credential | Nodes |
|---|---|
| Telegram API | Telegram Trigger, all Telegram message nodes, Send Admin Error Alert |
| Google Gemini API | Gemini Primary Model |
| Groq API | Groq Fallback Model |
| Query Auth | HTTP Request Page 1, Page 2, Page 3 |

For the Query Auth credential, use parameter name `api_key` and your SerpApi key as its value. The exported model settings are `models/gemini-3.5-flash-lite` and `openai/gpt-oss-20b`; choose an available compatible model in your own account if needed.

### 4. Create the shopping cache

In n8n, create a Data Table named `shopping_cache` with these columns:

| Column | Type |
|---|---|
| `query` | String |
| `reply` | String |
| `expires_at` | Date / dateTime |

Select your new table in **Get Cached Products** and **Save Products to Cache**. Confirm the upsert field mappings and query matching condition. Cache keys are trimmed, lowercased and whitespace-normalized. Expired entries are ignored; the workflow does not automatically delete expired rows.

### 5. Configure the error handler

In `Send Admin Error Alert`, replace the placeholder `YOUR_TELEGRAM_CHAT_ID` with your own numeric administrator chat ID (Fixed). Start a private conversation with the bot first. Save the error workflow. In the main workflow's Settings, select `Shopping Assistant Error Handler` as the Error Workflow, then save. These links must be set after import because IDs differ between instances.

### 6. Publish and test

Publish the main workflow to enable automatic Telegram webhook execution. Use a separate Telegram bot for testing if your existing workflow is already published, because a Telegram bot can have only one active webhook registration. Keep the main workflow and local services available. To test failure notification, use a separate temporary scheduled workflow with a Stop And Error node and the configured error handler; unpublish the temporary test immediately after verification.

## Example requests and expected behavior

| Input | Expected behavior |
|---|---|
| `Hi` | Welcome message, no search API call |
| `Mobile under 15000` | Up to five matching mobiles, if found |
| `Samsung mobile under 20000` | Brand and budget checks |
| `Black Nike shoes under 3000` | Brand, colour and budget checks |
| `Dell laptop with 16GB RAM under 60000` | Search up to three pages; matching products or fallback link |
| `Dell laptop under 100` | No-results message with Amazon search link, if no matches |
| Repeat an identical successful request within 30 minutes | Cached result, no new AI or search call |

These are expected outcomes, not a claim that live products or current prices have been verified in the sanitized export. For each search, confirm valid ASINs, positive prices, matching requirements, no duplicate ASINs and at most five results. Check execution history to verify that extra pages are skipped when enough matches exist.

## Privacy and limitations

- API credentials, private chat ID, previous webhook IDs, instance IDs and local Data Table bindings were removed or replaced in the public copies. No pinned execution data was present in the exports.
- The exported workflow saves execution data for debugging. Review n8n retention and redaction settings before accepting real customer traffic; the cache may contain user-entered shopping text. Do not upload execution logs, credential exports, database files or unredacted screenshots.
- Filters rely on the available search-result metadata and title text, which can miss valid products or occasionally match accessories or ambiguous specifications. They are not full product-detail verification.
- A maximum of three search requests per uncached product search does not cover the entire Amazon catalogue. Prices, availability and ratings can change, and API quotas apply. Model fallback and error notifications depend on the external services being available.
- The GitHub copy includes small consistency fixes to the exported logic; it has undergone static checks and focused expression tests, not a live n8n/Telegram end-to-end run. Reconnect credentials and test before publishing.

## GitHub-ready changes

1. Removed credential references and local instance metadata, regenerated webhook identifiers, cleared instance-specific Data Table selectors and error-workflow link, and replaced the administrator chat ID with a placeholder.
2. Set the exported workflows inactive to avoid accidental activation before configuration.
3. Corrected Pages 2 and 3 to check the product price rather than the requested budget for the positive-price condition; aligned all three page filters and enabled Page 1 Split Out's Always Output Data setting.
4. Aligned cache lookup and save normalization, standardized the HTTP keyword and sort configuration across pages, and set HTML parse mode and disabled attribution consistently for Telegram messages. Set the main workflow timezone to Asia/Kolkata.

The original working local workflows have not been modified.

## Project Demonstration

### 1. Complete n8n Workflow

![Workflow Architecture](screenshots/workflow.png)

### 2. Telegram Product Recommendations

![Product Results](screenshots/product-results.png)

### 3. No Products Handling

![No Products Found](screenshots/no-products.png)

### 4. Automatic Error Handling Workflow

![Error Handler](screenshots/error-handler.png)

### 5. Telegram Error Notification

![Error Notification](screenshots/error-notification.png)
