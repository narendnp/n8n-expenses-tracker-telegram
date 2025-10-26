# n8n Workflow Setup Guide

This guide covers importing the expense tracker workflow into n8n and configuring all the necessary credentials and settings.

## Prerequisites

Before starting, ensure you have:

- ✅ A running n8n instance (cloud or self-hosted)
- ✅ Telegram bot token (from [Telegram Setup](./telegram-setup.md))
- ✅ Google Gemini API key (from [Google Setup](./google-setup.md))
- ✅ Google Sheets credentials (from [Google Setup](./google-setup.md))
- ✅ OCR.Space API key (from [OCR Setup](./ocr-setup.md))
- ✅ Prepared Google Sheet (from [Sheets Setup](./sheets-setup.md))

## Step 1: Import the Workflow

First, you need to download the `expenses-tracker-flow-github.json` workflow file. Then you can import the workflow into n8n using one of the following methods:

### Method 1: Import from File

1. Open your n8n instance
2. Click on **Workflows** in the left sidebar
3. Click the **+** button or **Create new workflow**
4. In the workflow editor, click the three-dot menu (⋮) in the top-right
5. Select **Import from file**
6. Choose the `expenses-tracker-flow-github.json` file from this repository
7. Click **Open**
8. The workflow will be imported with all nodes and connections

### Method 2: Drag and Drop File
1. Open your n8n instance
2. Click on **Workflows** in the left sidebar
3. Click the **+** button or **Create new workflow**
4. Drag and drop the `expenses-tracker-flow-github.json` file into the workflow editor
5. The workflow will be imported automatically

### Method 3: Copy-Paste JSON

1. Open the `expenses-tracker-flow-github.json` file in a text editor
2. Copy the entire content
3. In n8n, create a new workflow
4. Click the three-dot menu (⋮) > **Import from clipboard**
5. Paste the JSON content
6. Click **Import**

## Step 2: Overview of the Workflow

After importing, you'll see these main nodes:

1. **Telegram Trigger** - Listens for incoming messages
2. **Is text message?** - Routes based on message type
3. **Acknowledge input** - Sends "Processing..." message
4. **Download photo** - Downloads photo from Telegram (if photo message)
5. **OCR Processing** - Extracts text from receipt photo
6. **LLM Agent - Text** - Processes text messages with AI
7. **LLM Agent - Photo** - Processes OCR results with AI
8. **Google Gemini Chat Model** (2 nodes) - AI language models
9. **Structured Output Parser** (2 nodes) - Formats AI output
10. **Supported scenario?** - Validates if message contains expense
11. **Transform the output** - Prepares data for Google Sheets
12. **Log expense record** - Saves to Google Sheets
13. **Acknowledge the expense** - Sends confirmation message
14. **Send un-supported scenario message** - Notifies about invalid input

## Step 3: Configure Telegram Credentials

You need to configure Telegram credentials for **5 nodes**:

### Nodes that need Telegram credentials:
1. Telegram Trigger
2. Acknowledge input
3. Download photo
4. Acknowledge the expense
5. Send un-supported scenario message

### Configuration steps for each node:

1. Click on a Telegram node (e.g., **Telegram Trigger**)
2. Look for the **Credentials** section
3. Click on the credential dropdown

#### If you haven't created credentials yet:

1. Click **Create New Credential**
2. A dialog will open
3. Enter your configuration:
   - **Credential Name**: Give it a name (e.g., "Expense Tracker Bot")
   - **Access Token**: Paste your Telegram bot token
4. Click **Save**

#### If you already created credentials:

1. Select the credential from the dropdown
2. It will be applied to the node

### Apply the same credential to all Telegram nodes:

Once you create the credential, select it for all 5 Telegram nodes mentioned above. This ensures consistency across the workflow.

## Step 4: Configure OCR.Space API

1. Click on the **OCR Processing** node (type: HTTP Request)
2. In the node settings, find the **Headers** section
3. Look for the header with name `apikey`
4. Replace `PUT-YOUR-API-KEY-HERE` with your actual OCR.Space API key
5. The configuration should look like:
   ```
   Name: apikey
   Value: K12345678901234
   ```
6. Click outside the field to save

## Step 5: Configure Google Gemini API

You need to configure Google Gemini credentials for **2 nodes**:

### Nodes that need Gemini credentials:
1. Google Gemini Chat Model (connected to LLM Agent - Text)
2. Google Gemini Chat Model1 (connected to LLM Agent - Photo)

### Configuration steps:

1. Click on **Google Gemini Chat Model** node
2. Look for the **Credentials** section
3. Click on the credential dropdown

#### Create new credential:

1. Click **Create New Credential**
2. Select **Google PaLM API** (used for Gemini)
3. Enter your configuration:
   - **Credential Name**: Give it a name (e.g., "Google Gemini API")
   - **API Key**: Paste your Gemini API key from Google Cloud
4. Click **Save**

#### Apply to both nodes:

1. Select the same credential for both Gemini nodes
2. This ensures both AI agents use the same API key

## Step 6: Configure Google Sheets Credentials

The expense tracker uses **Service Account** authentication for Google Sheets.

1. Click on the **Log expense record to google sheet** node
2. Look for the **Credentials** section
3. Click on the credential dropdown

### Configure Service Account:

1. Click on credentials dropdown and click **Create New Credential**
2. Choose **Service Account** authentication type
3. On the Service Account Email field, enter the `client_email` from your JSON file
4. For the Private Key field, open the JSON file and copy the entire value of the `private_key` field (starting from the `-----BEGIN PRIVATE KEY-----` line to the `-----END PRIVATE KEY-----` line)
5. Click **Save**

**Important**: 
- Make sure you've shared your Google Sheet with the service account email (found in the JSON file as `client_email`)
- The service account needs **Editor** permission on the sheet


## Step 7: Configure Google Sheets Node

After setting up credentials, configure the sheet details:

1. In the **Log expense record to google sheet** node, find these settings:

### Document/Spreadsheet:
- **By**: Select "ID" or "URL" or "List"
- **Document ID**: Paste your Google Sheet ID
  - Example: `1ABC123DEF456GHI789JKL`
  - Or paste the full URL

### Sheet/Range:
- **Sheet Name**: Enter `Expenses` (or your worksheet name)
- Must match exactly with your Google Sheet worksheet name

### Columns:
The workflow already has column mappings configured:
- **Date** → Column A (from expense_record.date)
- **Amount** → Column B (from expense_record.amount)
- **Currency** → Column C (from expense_record.currency)
- **Category** → Column D (from expense_record.category)
- **Description** → Column E (from expense_record.description)
- **ChatID** → Column F (from Telegram chat ID)

Verify these mappings match your Google Sheet structure.

## Step 8: Customize System Prompt (Optional)

The workflow uses an AI prompt to parse expenses. You can customize it:

1. Click on **LLM Agent - Text** or **LLM Agent - Photo** node
2. Find the **Options** section
3. Click on **System Message**
4. You'll see the full prompt

### Key customization options:

**Default Currency:**
- Change `default to "IDR"` to your preferred currency (e.g., USD, EUR)

**Categories:**
- Modify the category list to match your preferences
- Keep categories consistent with your Google Sheet validation

**Tone and Style:**
- Adjust the assistant's personality
- Current: "helpful and funny personal finance assistant"
- Change to suit your preference

**Date Handling:**
- Currently defaults to `{{ $today }}` if date not specified
- Adjust if you need different behavior

## Step 9: Test the Workflow

### Test with Telegram Trigger:

1. **Save** the workflow (top-right corner)
2. **Activate** the workflow (toggle switch next to the workflow name)
3. Open Telegram and find your bot
4. Send a test message:
   ```
   Spent 50000 on lunch today
   ```
5. Check n8n executions:
   - Click **Executions** in the left sidebar
   - You should see a new execution
   - Click on it to view the flow

### Verify each step:

1. **Telegram Trigger** should receive the message
2. **Is text message?** should route to text path
3. **Acknowledge input** should send "Processing..." to Telegram
4. **LLM Agent** should parse the expense
5. **Supported scenario?** should validate as "relevant: true"
6. **Transform** should format the data
7. **Log expense record** should add to Google Sheets
8. **Acknowledge** should send confirmation to Telegram

### Check Google Sheets:

1. Open your Google Sheet
2. Verify a new row was added with the expense data
3. Check all columns are populated correctly

## Step 10: Test Photo Processing

1. Take a clear photo of a receipt
2. Send it to your Telegram bot
3. Monitor the execution in n8n:
   - **Download photo** retrieves the image
   - **OCR Processing** extracts text
   - **LLM Agent - Photo** parses the OCR result
   - Data flows to Google Sheets

### Review Logs:

- Green nodes: Successful execution
- Red nodes: Errors
- Click on any node to see its input/output data

## Additional Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [n8n Workflow Templates](https://n8n.io/workflows/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Gemini API Docs](https://ai.google.dev/docs)