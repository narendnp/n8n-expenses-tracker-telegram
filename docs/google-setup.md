# Google Services Setup Guide

This guide covers setting up Google Cloud project, enabling necessary APIs, and creating credentials for the expense tracker.

## Overview

You'll need to set up two Google services:

1. **Google Gemini API** - For AI-powered expense parsing
2. **Google Sheets API** - For logging expenses to spreadsheets

## Part 1: Create a Google Cloud Project

### Step 1: Access Google Cloud Console

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Sign in with your Google account
3. Accept the Terms of Service if prompted

### Step 2: Create a New Project

1. Click on the project dropdown at the top of the page
2. Click **New Project**
3. Enter project details:
   - **Project name**: `expense-tracker` (or any name you prefer)
   - **Organization**: Leave as default (No organization)
   - **Location**: Leave as default
4. Click **Create**
5. Wait for the project to be created (takes a few seconds)
6. Select your new project from the dropdown

## Part 2: Set Up Google Gemini API

### Step 1: Enable Generative Language API

1. In the Google Cloud Console, go to **APIs & Services** > **Library**
2. Search for "Generative Language API"
3. Click on **Generative Language API**
4. Click **Enable**
5. Wait for the API to be enabled

### Step 2: Create API Credentials

1. Go to **APIs & Services** > **Credentials**
2. Click **Create Credentials** > **API Key**
3. An API key will be generated
4. Copy and save this API key securely
5. (Optional) Click **Edit API key** to restrict the key:
   - Under **API restrictions**, select "Restrict key"
   - Check "Generative Language API"
   - Click **Save**

You should receive a JSON response listing available models.

## Part 3: Set Up Google Sheets API 

### Step 1: Enable Google Sheets API

1. In the Google Cloud Console, go to **APIs & Services** > **Library**
2. Search for "Google Sheets API"
3. Click on **Google Sheets API**
4. Click **Enable**
5. Wait for the API to be enabled

### Step 2: Create Service Account

1. Go to **APIs & Services** > **Credentials**
2. Click **Create Credentials** > **Service Account**
3. Enter details:
   - **Service account name**: `expense-tracker-sa`
   - **Service account ID**: (auto-generated)
   - **Description**: "Service account for expense tracker"
4. Click **Create and Continue**
5. Skip role assignment (click **Continue**)
6. Click **Done**

### Step 3: Create Service Account Key

1. Click on the service account you just created
2. Go to **Keys** tab
3. Click **Add Key** > **Create new key**
4. Choose **JSON** format
5. Click **Create**
6. A JSON file will be downloaded - keep this secure
7. This file contains your service account credentials

### Step 4: Share Google Sheet with Service Account

1. Open the JSON file you downloaded
2. Find the `client_email` field (looks like: `expense-tracker-sa@project-id.iam.gserviceaccount.com`)
3. Copy this email address
4. Open your Google Sheet (after creating it - see [Sheets Setup Guide](./sheets-setup.md))
5. Click **Share** button
6. Add the service account email
7. Give it **Editor** permission
8. Uncheck "Notify people" (service accounts don't receive emails)
9. Click **Send**

**Important**: You must share your Google Sheet with this service account email, otherwise n8n won't be able to access it.

## Part 4: Configure Credentials in n8n

### For Google Gemini (API Key)

1. In n8n, open the workflow
2. Find the **Google Gemini Chat Model** nodes
3. Click on the credentials dropdown
4. Select "Create New Credential"
5. Enter your Gemini API key
6. Name it "Google Gemini API"
7. Click **Save**
8. Apply this credential to both Gemini nodes

### For Google Sheets

This expense tracker uses Service Account authentication for Google Sheets:

1. In n8n, open the workflow
2. Find the **Log expense record to google sheet** node
3. Click on the credentials dropdown
4. Select "Create New Credential"
5. Choose **Service Account** authentication type
6. On the Service Account Email field, enter the `client_email` from your JSON file
7. For the Private Key field, open the JSON file and copy the entire value of the `private_key` field (starting from the `-----BEGIN PRIVATE KEY-----` line to the `-----END PRIVATE KEY-----` line)
8. Click **Save**

**Important Notes**:
- Ensure you've shared your Google Sheet with the service account email
- The service account needs **Editor** permission on the sheet

## API Quotas and Limits

### Google Gemini API
- **Free tier**: 60 requests per minute
- **Pricing**: Check [Google AI Pricing](https://ai.google.dev/pricing)
- Monitor usage in Google Cloud Console

### Google Sheets API
- **Read requests**: 300 per minute per project
- **Write requests**: 300 per minute per project
- Most personal use cases stay within free limits

## Next Steps

After configuring Google services:

1. Set up [OCR.Space API](./ocr-setup.md) for receipt scanning
2. Prepare your [Google Sheets](./sheets-setup.md) structure
3. Import and configure the [n8n workflow](./n8n-setup.md)

## Additional Resources

- [Google Cloud Console](https://console.cloud.google.com/)
- [Google Gemini API Documentation](https://ai.google.dev/docs)
- [Google Sheets API Documentation](https://developers.google.com/sheets/api)
- [OAuth 2.0 Overview](https://developers.google.com/identity/protocols/oauth2)

---

**Important**: Keep all credentials secure and never share them publicly.
