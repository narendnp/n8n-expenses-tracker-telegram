# Telegram Bot Setup Guide

This guide will walk you through creating and configuring a Telegram bot for the expense tracker.

## Step 1: Create a Telegram Bot

1. Open Telegram and search for **@BotFather** (the official bot for creating bots)
2. Start a conversation with BotFather by clicking **Start**
3. Send the command `/newbot` to create a new bot
4. BotFather will ask you to choose a name for your bot
   - Example: "My Expense Tracker"
   - This is the display name users will see
5. Next, choose a username for your bot
   - Must end with "bot" (e.g., `my_expense_tracker_bot`)
   - Must be unique across all Telegram
   - Cannot contain spaces

## Step 2: Get Your Bot Token

After creating the bot, BotFather will provide you with a **bot token**. It looks like this:

```
1234567890:ABCdefGHIjklMNOpqrsTUVwxyz123456789
```

**Important**: 
- Keep this token secure and private
- Never share it publicly or commit it to version control
- Anyone with this token can control your bot

## Step 3: Save Bot Information

Save the following information for later use:

- **Bot Name**: Your bot's display name
- **Bot Username**: @your_bot_username
- **Bot Token**: The authentication token provided by BotFather

## Step 4: Configure Bot Settings (Optional)

You can customize your bot's behavior using BotFather commands:

### Set Bot Description
```
/setdescription
```
Choose your bot, then enter a description:
```
Your personal expense tracking assistant. Send me your expenses via text or photo, and I'll log them automatically!
```

### Set About Text
```
/setabouttext
```
Choose your bot, then enter:
```
AI-powered expense tracker that logs your spending to Google Sheets.
```

### Set Bot Commands
```
/setcommands
```
Choose your bot, then enter these commands:
```
start - Start using the bot
help - Get help and usage instructions
```

### Set Bot Profile Picture
```
/setuserpic
```
Choose your bot and upload a profile picture (optional)

## Step 5: Test Your Bot

1. Search for your bot in Telegram using the username (e.g., @my_expense_tracker_bot)
2. Click **Start** to begin a conversation
3. At this point, the bot won't respond yet (workflow needs to be set up)

## Step 6: Get Your Chat ID (Optional)

To find your Telegram Chat ID (useful for testing):

1. Send a message to your bot
2. Open this URL in your browser (replace `YOUR_BOT_TOKEN` with your actual token):
   ```
   https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
   ```
3. Look for the `chat` object in the response. The `id` field is your Chat ID

Example response:
```json
{
  "ok": true,
  "result": [{
    "message": {
      "chat": {
        "id": 123456789,
        "first_name": "John",
        "type": "private"
      }
    }
  }]
}
```

## Step 7: Configure Bot in n8n

When setting up the n8n workflow:

1. In n8n, find all Telegram nodes:
   - **Telegram Trigger** node
   - **Acknowledge input** node
   - **Acknowledge the expense** node
   - **Send un-supported scenario message** node
   - **Download photo** node

2. For each node, create or select Telegram credentials:
   - Click on the **Credentials** dropdown
   - Select "Create New Credential"
   - Enter your bot token in the **Access Token** field
   - Give the credential a name (e.g., "Expense Tracker Bot")
   - Click **Save**

3. Use the same credential for all Telegram nodes to ensure consistency

## Security Best Practices

1. **Token Security**
   - Never share your bot token publicly
   - Rotate tokens if compromised (use `/revoke` in BotFather)
   - Use environment variables for tokens in production

2. **Bot Privacy**
   - Consider setting privacy mode using `/setprivacy` in BotFather
   - This prevents the bot from seeing all messages in groups

3. **Access Control**
   - The current workflow allows any user to interact with your bot
   - Consider adding authentication/authorization logic if needed
   - You can filter messages by Chat ID in n8n to restrict access

## Troubleshooting

### Bot doesn't respond
- Verify the token is correct (no extra spaces)
- Ensure the n8n workflow is activated
- Check the Telegram Trigger node is properly configured
- Check n8n execution logs for errors

### "Unauthorized" error
- Your bot token is invalid or revoked
- Get a new token from BotFather

### Bot can't receive messages
- Ensure you've clicked "Start" in the bot conversation
- Check that the Telegram Trigger node is listening for "message" updates
- Verify your n8n instance has internet access

## Next Steps

After configuring your Telegram bot:

1. Proceed to [Google Services Setup](./google-setup.md) to configure APIs
2. Set up [OCR.Space API](./ocr-setup.md) for receipt scanning
3. Import and configure the [n8n workflow](./n8n-setup.md)

## Useful BotFather Commands Reference

- `/newbot` - Create a new bot
- `/mybots` - List your bots and manage them
- `/setname` - Change bot name
- `/setdescription` - Change bot description
- `/setabouttext` - Change bot about text
- `/setuserpic` - Change bot profile photo
- `/setcommands` - Set bot commands
- `/deletebot` - Delete a bot
- `/revoke` - Revoke bot token and generate a new one
- `/setprivacy` - Set privacy mode for groups

---

**Pro Tip**: Keep a secure document with your bot token and other credentials. You'll need them during the n8n workflow configuration.
