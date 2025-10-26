# Google Sheets Setup Guide

This guide will help you create and configure a Google Sheets spreadsheet to store your expense data.

## Overview

The expense tracker logs all expenses to a Google Sheet with structured columns. This makes it easy to view, analyze, and export your expense data.

## Step 1: Create a New Google Sheet

1. Go to [Google Sheets](https://sheets.google.com)
2. Sign in with your Google account
3. Click the **+** button or **Blank** to create a new spreadsheet
4. Name your spreadsheet (e.g., "Expense Tracker 2025")

## Step 2: Set Up the Expenses Sheet

### Create the Expenses Worksheet

1. By default, you'll have a sheet named "Sheet1"
2. Rename it to **Expenses**:
   - Right-click on the sheet tab at the bottom
   - Select "Rename"
   - Enter "Expenses"
   - Press Enter

### Add Column Headers

In the first row, add these column headers:

| Column A | Column B | Column C | Column D | Column E | Column F |
|----------|----------|----------|----------|----------|----------|
| **Date** | **Amount** | **Currency** | **Category** | **Description** | **ChatID** |

Here's what each column represents:

- **Date**: The date of the expense (format: YYYY-MM-DD)
- **Amount**: The expense amount (numeric value)
- **Currency**: The currency code (e.g., IDR, USD, EUR)
- **Category**: The expense category (e.g., Food & Beverage, Transportation)
- **Description**: A brief description of the expense
- **ChatID**: The Telegram chat ID (for tracking which user submitted the expense)

### Format the Headers

1. Select row 1 (the header row)
2. Make the text **bold**
3. Add a background color (optional):
   - Click the fill color icon
   - Choose a light color (e.g., light blue or light gray)
4. Align text to center (optional)
5. Freeze the header row:
   - Click **View** > **Freeze** > **1 row**

## Step 3: Format Columns

Apply proper formatting to each column:

### Date Column (Column A)
1. Select column A (click on the column letter)
2. Click **Format** > **Number** > **Date**
3. This ensures dates are properly formatted

### Amount Column (Column B)
1. Select column B
2. Click **Format** > **Number** > **Number**
3. Set decimal places to 2
4. This ensures proper number formatting

### Currency Column (Column C)
1. Select column C
2. Click **Format** > **Number** > **Plain text**
3. This preserves currency codes as text

### Category Column (Column D)
1. Select column D
2. Click **Format** > **Number** > **Plain text**

### Description Column (Column E)
1. Select column E
2. Click **Format** > **Number** > **Plain text**
3. Adjust column width to accommodate longer descriptions:
   - Double-click the right edge of column E header to auto-fit
   - Or manually drag to desired width

### ChatID Column (Column F)
1. Select column F
2. Click **Format** > **Number** > **Plain text**
3. This prevents chat IDs from being interpreted as numbers

## Step 4: Add Data Validation (Optional)

Add data validation to the Category column to ensure consistency:

1. Select the entire Category column (Column D, starting from D2)
2. Click **Data** > **Data validation**
3. Under **Criteria**, select **List of items**
4. Enter these categories separated by commas:
   ```
   Food & Beverage, Transportation, Utilities, Shopping, Entertainment, Health, Education, Housing, Travel, Groceries, Subscriptions, Gifts, Insurance, Investment, Phone & Internet, Bank Fees, Charity, Childcare, Pets, Other
   ```
5. Check **Show dropdown list in cell**
6. For **On invalid data**, select "Reject input" or "Show warning"
7. Click **Save**

This creates a dropdown list that helps maintain category consistency.

## Step 5: Get Your Sheet ID

You'll need the Sheet ID to configure n8n:

1. Look at the URL of your Google Sheet:
   ```
   https://docs.google.com/spreadsheets/d/1ABC123DEF456GHI789JKL/edit#gid=0
   ```

2. The Sheet ID is the long string between `/d/` and `/edit`:
   ```
   1ABC123DEF456GHI789JKL
   ```

3. Copy this ID - you'll need it for n8n configuration

4. The worksheet ID (gid) is typically `0` for the first sheet

## Step 6: Share the Sheet with Service Account (Required)

Since this expense tracker uses Service Account authentication, you must share your sheet with the service account:

1. Open the service account JSON key file you downloaded from Google Cloud
2. Find the `client_email` field
   - It looks like: `expense-tracker-sa@project-id.iam.gserviceaccount.com`
3. Copy this email address

4. In your Google Sheet, click the **Share** button in the top-right corner
5. In the "Add people and groups" field, paste the service account email
6. Select **Editor** permission from the dropdown
7. **Important**: Uncheck "Notify people" (service accounts don't receive emails)
8. Click **Send**

You should now see the service account email in the list of people with access to your sheet.

**Verification**:
- The service account email should appear in the sharing settings
- Permission level should be "Editor"
- If you don't do this step, n8n will get "Permission denied" errors

## Step 7: Get Your Sheet ID

Add a few sample rows to test the setup:

| Date | Amount | Currency | Category | Description | ChatID |
|------|--------|----------|----------|-------------|--------|
| 2025-01-15 | 150000 | IDR | Food & Beverage | Lunch at cafe | 123456789 |
| 2025-01-15 | 50000 | IDR | Transportation | Grab to office | 123456789 |
| 2025-01-16 | 200000 | IDR | Shopping | New t-shirt | 123456789 |

This helps verify that data is being appended correctly when you test the workflow.

## Step 8: Create Additional Analysis Sheets (Optional)

You can create additional sheets for analysis:

### Summary Sheet

Create a "Summary" sheet with:

1. Click the **+** button at the bottom to add a new sheet
2. Name it "Summary"
3. Add these analysis sections:

**Total by Category:**
```
Category        | Total
================|=======
Food & Beverage | =SUMIF(Expenses!D:D,"Food & Beverage",Expenses!B:B)
Transportation  | =SUMIF(Expenses!D:D,"Transportation",Expenses!B:B)
... (repeat for each category)
```

**Monthly Totals:**
```
Month   | Total
========|=======
2025-01 | =SUMIFS(Expenses!B:B,Expenses!A:A,">=2025-01-01",Expenses!A:A,"<2025-02-01")
2025-02 | =SUMIFS(Expenses!B:B,Expenses!A:A,">=2025-02-01",Expenses!A:A,"<2025-03-01")
```

### Charts and Visualizations

Create charts to visualize your expenses:

1. Select your data range in the Expenses sheet
2. Click **Insert** > **Chart**
3. Choose chart type:
   - **Pie Chart**: For category distribution
   - **Line Chart**: For expenses over time
   - **Bar Chart**: For comparing categories
4. Customize the chart as needed
5. Move the chart to a separate sheet if desired

## Configuration in n8n

When configuring the n8n workflow:

### In the "Log expense record to google sheet" node:

1. **Document**: 
   - Select "By URL" or "By ID"
   - Enter your Sheet ID or full URL

2. **Sheet**:
   - Select "Expenses" (or enter manually)

3. **Columns**:
   - Map each field from the workflow to your sheet columns:
     - Date → Column A
     - Amount → Column B
     - Currency → Column C
     - Category → Column D
     - Description → Column E
     - ChatID → Column F

4. **Options**:
   - Enable "Use Append" to add new rows
   - This ensures data is appended rather than overwriting

## Data Management Best Practices

### Regular Backups

1. **Download as Excel or CSV**:
   - Click **File** > **Download**
   - Choose **Microsoft Excel (.xlsx)** or **CSV**
   - Save to a backup location

2. **Use Google Sheets Version History**:
   - Click **File** > **Version history** > **See version history**
   - View and restore previous versions if needed

### Data Validation

Periodically review your expense data for:
- Duplicate entries
- Incorrect categories
- Missing information
- Unusual amounts

### Privacy Considerations

1. **Access Control**:
   - Keep the sheet private (don't make it public)
   - Only share with necessary accounts
   - Review sharing settings regularly

2. **Sensitive Information**:
   - Be mindful of descriptions (avoid sensitive details)
   - Consider using codes for private expenses
   - Regular financial data should be treated as confidential

## Troubleshooting

### "Permission denied" error in n8n

**Solution**:
- For OAuth: Re-authenticate in n8n credentials
- For Service Account: Verify the sheet is shared with the service account email
- Check that Editor permission is granted

### Data not appearing in sheet

**Solution**:
- Verify the Sheet ID is correct
- Check that the worksheet name matches exactly ("Expenses")
- Ensure column mappings are configured correctly
- Check n8n execution logs for errors

### Wrong column mapping

**Solution**:
- In n8n, review the column mappings in the Google Sheets node
- Ensure each field maps to the correct column
- Test with sample data

### Date format issues

**Solution**:
- Ensure Date column is formatted as Date in Google Sheets
- In n8n, check that dates are in YYYY-MM-DD format
- Adjust formatting if needed

### Numbers stored as text

**Solution**:
- Reformat the Amount column as Number
- For existing data, use Google Sheets' "Convert to number" feature

## Advanced Features

### Conditional Formatting

Add visual indicators based on expense amounts:

1. Select the Amount column
2. Click **Format** > **Conditional formatting**
3. Add rules:
   - High expenses (>500,000): Red background
   - Medium expenses (100,000-500,000): Yellow background
   - Low expenses (<100,000): Green background
4. Adjust thresholds based on your currency and spending

### Formulas for Analysis

Add these formulas in a Summary sheet:

**Total Expenses:**
```
=SUM(Expenses!B:B)
```

**Average Expense:**
```
=AVERAGE(Expenses!B:B)
```

**Number of Expenses:**
```
=COUNTA(Expenses!A:A)-1
```

**Top Category:**
```
=INDEX(Expenses!D:D,MATCH(MAX(COUNTIF(Expenses!D:D,Expenses!D:D)),COUNTIF(Expenses!D:D,Expenses!D:D),0))
```

### Integrations

Consider integrating with other tools:
- **Google Data Studio**: For advanced dashboards
- **Google Apps Script**: For custom automation
- **Export to CSV**: For use in Excel or accounting software

## Next Steps

After setting up your Google Sheet:

1. Import and configure the [n8n workflow](./n8n-setup.md)
2. Test the complete system with sample expenses
3. Start tracking your expenses via Telegram

## Additional Resources

- [Google Sheets Help Center](https://support.google.com/docs/topic/9054603)
- [Google Sheets Function List](https://support.google.com/docs/table/25273)
- [Data Validation Guide](https://support.google.com/docs/answer/186103)
- [Conditional Formatting](https://support.google.com/docs/answer/78413)

---

**Pro Tip**: Regularly review your expense data at the end of each month. This helps identify spending patterns and opportunities to save money.
