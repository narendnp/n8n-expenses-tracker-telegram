# OCR.Space API Setup Guide

This guide will help you set up OCR.Space API for optical character recognition (OCR) to read text from receipt photos.

## What is OCR.Space?

OCR.Space is a free online OCR API service that converts images to text. The expense tracker uses it to extract text from receipt photos before sending them to the AI for parsing.

## Step 1: Create an OCR.Space Account

1. Go to [OCR.Space](https://ocr.space/ocrapi)
2. Scroll down to the **Free OCR API** section
3. Click on **Register for free API key**
4. You'll be taken to the registration page

## Step 2: Register for Free API Key

1. Fill in the registration form:
   - **Email address**: Your valid email address
   - **First Name**: Your first name
   - **Last Name**: Your last name
   - Check the box to agree to terms of service

2. Click **Register**

3. Check your email inbox for a message from OCR.Space
   - Subject line: "Your OCR.Space API Key"
   - The email contains your free API key

## Step 3: Copy Your API Key

The API key in the email looks like this:
```
K12345678901234
```

**Important**: Save this key securely. You'll need it to configure the n8n workflow.

## Free Tier Limits

The free tier includes:

- **25,000 requests per month**
- **Max file size**: 1 MB
- **Supported formats**: JPG, PNG, GIF, PDF, BMP
- **Rate limit**: 10 requests per 10 seconds (for free tier)
- **OCR languages**: 24+ languages supported

For most personal expense tracking, the free tier is sufficient.

## Step 4: Configure API Key in n8n

1. Open your n8n workflow
2. Find the **OCR Processing** node (type: HTTP Request)
3. Click on the node to open its settings
4. Look for **Headers** section
5. Find the header parameter with name `apikey`
6. Replace `PUT-YOUR-API-KEY-HERE` with your actual OCR.Space API key
7. Click **Save** or **Execute Node** to test

### Configuration Details:

The OCR Processing node is configured as follows:
- **Method**: POST
- **URL**: `https://api.ocr.space/parse/image`
- **Content Type**: multipart/form-data
- **Headers**: 
  - `apikey`: YOUR_API_KEY
- **Body**: Image binary data from Telegram

## Supported Languages

OCR.Space supports multiple languages. Common ones include:

- `eng` - English
- `spa` - Spanish
- `fre` - French
- `ger` - German
- `chi_sim` - Chinese Simplified
- `jpn` - Japanese
- `kor` - Korean
- `vie` - Vietnamese
- `ara` - Arabic

To change the OCR language:
1. In the **OCR Processing** node
2. Add a query parameter `language` with the desired language code
3. Default is English if not specified

## Monitoring Usage

To monitor your API usage:

1. Check the email from OCR.Space
2. Look for usage statistics (if provided)
3. Keep track of requests manually
4. Free tier: 25,000 requests/month should be sufficient for personal use

## Next Steps

After setting up OCR.Space:

1. Prepare your [Google Sheets](./sheets-setup.md) structure
2. Import and configure the [n8n workflow](./n8n-setup.md)
3. Test the complete workflow with a receipt photo

## Additional Resources

- [OCR.Space Documentation](https://ocr.space/ocrapi)
- [OCR.Space API Reference](https://ocr.space/OCRAPI)
- [Supported File Formats](https://ocr.space/ocrapi#file)
- [Language Codes](https://ocr.space/ocrapi#language)

