# Lead Contact Finder (n8n)

Reads company websites from a Google Sheet, collects public contact details from each home page, adds a short AI summary and lead score, and saves the result to the sheet.

**Status:** tested and working.

## What you get

| Field | Meaning |
|---|---|
| `emails`, `phones`, `socials` | Public contact details found on the home page |
| `summary` | One sentence about the business |
| `score` | 0 to 100, how likely the business benefits from automation |
| `status` | `ok`, `website_failed` or `ai_failed` |

**Stack:** n8n, Google Sheets, HTTP Request, JavaScript, OpenRouter

## Flow

Start → Read Companies → Loop → Get Website → Extract Contacts → AI Score → Build Result → Save Result

## Setup

1. In n8n, import `workflow.json`.
2. Create a Google Sheet with two tabs:
   - `Companies` with columns: `company`, `website`
   - `Results` with columns: `company`, `website`, `emails`, `phones`, `socials`, `status`, `summary`, `score`
3. Replace `YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes and add your Google account.
4. In **AI Score**, add a Header Auth credential: name `Authorization`, value `Bearer <your OpenRouter key>`.
5. Run the workflow.

## Error handling

If a website or the AI call fails, the loop continues and the `status` column shows `website_failed` or `ai_failed`.

## Limits

Only the home page is checked. Some websites block automated requests or load content with JavaScript.
