# Week 3 Day 4: n8n Automation, Google Sheets to Gmail

An n8n workflow that reads rows from a Google Sheet, turns them into a clean email, and sends it with Gmail.

## Workflow
```
Manual Trigger → Google Sheets (Get Rows) → Code (Build Email) → Gmail (Send)
```

| Node | What it does |
|---|---|
| Manual Trigger | Starts the workflow when I click Execute |
| Get Rows | Reads every row from my sheet |
| Build Email | Joins all rows into one subject and one readable body |
| Send Email | Sends the email to the address I chose |

## My sheet
Columns: **Name | Course | Status**

## Example email
```
Subject: Data Summary from Google Sheet (2026-12-05)

Hi,

Here is the latest data from the sheet (3 rows):

1. Name: Priya | Course: GenAI | Status: Active
2. Name: Arun | Course: Python | Status: Completed
3. Name: Meena | Course: GenAI | Status: Active
```

## How to use it
1. In n8n: **Workflows → Import from File** → pick `Sheets_to_Gmail.json`.
2. Open **Get Rows**, connect your Google Sheets account, paste your sheet URL.
3. Open **Send Email**, connect Gmail, type the address to send to.
4. Click **Execute workflow**. Every node should turn green.

## What I learned
Google Sheets gives one item per row. The Code node joins them so only **one** email is sent, not one per row.
