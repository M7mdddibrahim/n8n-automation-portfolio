# n8n automation demos

Three demo workflows built in n8n. They are demos, not client projects.

## 1. Email to ticket

Gmail → Google Sheets → auto-reply → Telegram alert

- Each new email becomes a numbered ticket with a category
- The sender gets a reply with the ticket number
- Later replies update the same ticket
- Duplicates and automatic emails are filtered out

## 2. AI triage and routing

Gmail → AI → check the answer → route

- Urgent emails go to Telegram
- Sales leads are saved and spam is archived
- Replies are drafted for a person to approve, never sent automatically

**If the AI fails:** it is tried up to 3 times. After that, or if the answer is invalid, the email is still saved, marked for review, and a Telegram alert is sent.

## 3. Lead capture and daily report

Web form → saved lead → AI-written reply → Telegram alert, plus a daily report

- The lead is saved before the AI runs
- The daily report's numbers are counted by code, not by the AI

**If the AI fails:** the person gets a standard reply, and the report arrives without its summary.
**If the email fails:** the lead stays saved and an error alert goes to Telegram.

## Built with

n8n, Gmail, Google Sheets, Telegram, Groq and JavaScript
