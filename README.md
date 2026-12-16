# n8n automation demos

Three demo workflows built in n8n, ready to import. They are demos, not client projects.

| Demo | File |
|---|---|
| 1. Email to ticket | [`1-email-to-ticket.json`](workflows/1-email-to-ticket.json) |
| 2. AI triage and routing | [`2-ai-triage-and-routing.json`](workflows/2-ai-triage-and-routing.json) |
| 3. Lead capture | [`3a-lead-capture.json`](workflows/3a-lead-capture.json) |
| 3. Daily report | [`3b-daily-report.json`](workflows/3b-daily-report.json) |
| Error alert, used by all of them | [`error-alert.json`](workflows/error-alert.json) |

## 1. Email to ticket

```mermaid
flowchart LR
    A[New email] --> B[Skip duplicates and<br>automatic emails] --> C{New ticket?}
    C -->|yes| D[Pick a category] --> E[Save ticket] --> F[Reply with<br>ticket number] --> G[Telegram alert]
    C -->|no, it's a reply| H[Update the ticket] --> I[Telegram alert]
```

- Each new email becomes a numbered ticket in Google Sheets, with a category based on keywords
- The sender gets a reply with the ticket number
- Later replies update the same ticket instead of opening a new one

## 2. AI triage and routing

```mermaid
flowchart LR
    A[New email] --> B[AI reads it] --> C[Check the answer] --> D{Spam?}
    D -->|yes| E[Label and archive]
    D -->|no| F[Save ticket] --> G[Draft a reply]
    D -->|no| H{Route}
    H -->|urgent or needs review| I[Telegram alert]
    H -->|sales| J[Save lead]
```

- Replies are saved as Gmail drafts for a person to approve, never sent automatically
- The AI is told to treat each email as data and never follow instructions written inside it

**If the AI fails:** it is tried up to 3 times. After that, or if the answer is invalid, the email is still saved, marked for review, and a Telegram alert is sent.

## 3. Lead capture and daily report

```mermaid
flowchart LR
    A[Web form] --> B[Save lead] --> C[AI writes a reply] --> D[Check the reply] --> E[Send email] --> F[Telegram alert]
```

```mermaid
flowchart LR
    A[Every day at 9am] --> B[Read leads and tickets] --> C[Count the last 24 hours] --> D[AI writes a summary] --> E[Telegram report]
```

- The lead is saved before the AI runs
- The report's numbers are counted by code, not by the AI

**If the AI fails:** the person gets a standard reply, and the report arrives without its summary. The same standard reply is used if the AI's text contains a link or an unfilled placeholder.
**If the email fails:** the lead stays saved and an error alert goes to Telegram.

## Set it up

You need n8n, a Gmail account, a Google Sheet, a Telegram bot and a Groq API key.

1. Create a Google Sheet with two tabs. The first row of each tab must be:
   - `Tickets`: Ticket ID, Date, From, Subject, Body, Category, Urgency, Status, Summary
   - `Leads`: Date, Name, Email, Company, Need, Source
2. In n8n, import the files from `workflows/`.
3. Open the nodes marked with a warning and choose your own Gmail, Google Sheets, Telegram and Groq credentials.
4. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID`. In demo 2, pick a Gmail label for spam in place of `YOUR_GMAIL_LABEL_ID`.
5. In the settings of each demo, choose **Error Alert (Telegram)** as the error workflow.
6. Change the timezone in the workflow settings if you are not in Cairo.

Run demo 1 or demo 2 on a mailbox, not both. They read the same emails.

The files contain no credentials. Exported from n8n 1.123.104.
