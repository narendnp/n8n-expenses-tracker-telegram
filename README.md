# Telegram Expenses Tracker with n8n

An automated expense tracking system powered by n8n workflow automation and AI. Track your personal expenses by simply messaging a Telegram bot with text or photos of receipts. The bot uses Google Gemini AI to parse expense information and automatically logs it to Google Sheets.

## Features

- **Multiple Input Methods**: Send expenses via text message or receipt photos
- **AI-Powered Parsing**: Uses Google Gemini to intelligently extract expense details
- **OCR Support**: Automatically reads receipt information from photos using OCR.Space API
- **Automatic Categorization**: Classifies expenses into predefined categories
- **Multi-Currency Support**: Handles different currencies with configurable defaults
- **Google Sheets Integration**: Automatically logs all expenses to a spreadsheet

## How It Works

1. User sends a message to the Telegram bot with expense details (text or photo)
2. The bot receives the message and triggers the n8n workflow
3. For photos: Downloads the image, performs OCR, then sends text to AI
4. For text: Directly processes the message content with AI
5. Google Gemini AI parses the expense information and structures it
6. The workflow validates the parsed data
7. Valid expenses are logged to Google Sheets with date, amount, currency, category, and description
8. The bot sends a confirmation message back to the user

## Prerequisites

Before setting up this expense tracker, you'll need:

- **n8n Instance**: A running n8n server (self-hosted or cloud)
- **Telegram Account**: For creating and interacting with the bot
- **Google Account**: For Google Sheets and Gemini API access
- **OCR.Space Account**: For OCR processing (free tier available)
- **Google Cloud Project**: With Sheets API enabled and Service Account created for authentication

## Quick Start

1. **Set up your Telegram Bot** - Follow [Telegram Bot Setup Guide](./docs/telegram-setup.md)
2. **Configure Google Services** - Follow [Google Services Setup Guide](./docs/google-setup.md)
3. **Get OCR API Key** - Follow [OCR.Space Setup Guide](./docs/ocr-setup.md)
4. **Import and Configure n8n Workflow** - Follow [n8n Workflow Setup Guide](./docs/n8n-setup.md)
5. **Prepare Google Sheets** - Follow [Google Sheets Setup Guide](./docs/sheets-setup.md)

## Expense Categories

The bot automatically categorizes expenses into these categories:

- Food & Beverage
- Transportation
- Utilities
- Shopping
- Entertainment
- Health
- Education
- Housing
- Travel
- Groceries
- Subscriptions
- Gifts
- Insurance
- Investment
- Phone & Internet
- Bank Fees
- Charity
- Childcare
- Pets
- Other

## Usage Examples

### Text Input
Simply send a message to your bot:
```
Spent $15 on lunch at the cafe
```

### Receipt Photo
Take a photo of a receipt and send it to the bot **without any text/captions**. The OCR will read the text and AI will extract the expense details.

### Supported Information
The AI can extract:
- **Date**: Defaults to today if not specified
- **Amount**: Required (numeric value)
- **Currency**: Defaults to IDR (configurable in workflow)
- **Category**: Auto-selected from predefined categories
- **Description**: Brief summary of the expense

## Workflow Overview

The n8n workflow consists of these main components:

1. **Telegram Trigger**: Listens for incoming messages
2. **Message Type Router**: Determines if message is text or photo
3. **Photo Processing Path**: Downloads photo → OCR scan → AI parsing
4. **Text Processing Path**: Direct AI parsing
5. **AI Agent**: Uses Google Gemini to extract structured expense data
6. **Validation**: Checks if the message contains valid expense information
7. **Google Sheets Logger**: Records valid expenses to spreadsheet
8. **Response Handler**: Sends confirmation or error messages back to user

## Configuration

After importing the workflow, you'll need to configure:

1. **Telegram Credentials**: All Telegram nodes (Trigger, Acknowledge, Response nodes)
2. **OCR.Space API Key**: In the "OCR Processing" HTTP Request node
3. **Google Gemini API**: In both "Google Gemini Chat Model" nodes
4. **Google Sheets Service Account**: Service Account JSON key for authentication and sheet access

See the [n8n Workflow Setup Guide](./docs/n8n-setup.md) for detailed configuration steps.

## Support

For detailed setup instructions, refer to the documentation in the `docs/` folder. For issues specific to:
- n8n: Visit [n8n documentation](https://docs.n8n.io/)
- Telegram Bots: Visit [Telegram Bot API](https://core.telegram.org/bots/api)
- Google APIs: Visit [Google Cloud Console](https://console.cloud.google.com/)


## Credits
This work forked from [this workflow](https://n8n.io/workflows/6970-track-expenses-from-telegram-to-google-sheets-with-gpt-41-mini/). Cleaned and fixed some credentials/API parameter, and added image support.

---

**Note**: This is a personal finance tracking tool. Always review logged expenses for accuracy and keep backups of your financial data.
