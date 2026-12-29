# AI Customer Support Automation

An n8n demo workflow for AI-assisted customer support, FAQ-based replies, ticket logging, and human escalation.

## Workflow overview

1. A customer submits their email address and question through an n8n form.
2. The workflow reads approved FAQ entries from Google Sheets.
3. Ollama (model: `qwen2.5vl:3b`) selects the closest FAQ match.
4. The workflow answers using the approved FAQ answer, or marks the request for human follow-up when no suitable match is found or the message contains a sensitive support keyword.
5. The ticket is stored in Google Sheets.
6. An email reply is sent to the customer; escalated cases also trigger an email alert to the support team.

## Requirements

- n8n
- Ollama running locally with `qwen2.5vl:3b` pulled
- Google Sheets credentials and a sheet containing `Question` and `Answer` columns
- Email/SMTP credentials configured in n8n

## Setup

1. Import `workflows/support-workflow.json` into n8n.
2. Configure the Google Sheets nodes with your spreadsheet and worksheet.
3. Configure the email nodes with valid sender and support-team addresses.
4. Make sure the Ollama endpoint is reachable from the n8n environment. The exported workflow currently uses `http://host.docker.internal:11434/api/generate`, suitable for a local Docker-to-host setup; change it if your deployment differs.
5. Test with a normal FAQ question and with a request that should be escalated before activating it.

## Important notes

- This repository contains an example workflow export, not a hosted service.
- Credentials, spreadsheet IDs, worksheet names, sender addresses, and the support-team recipient must be configured after import.
- The escalation keyword check is a simple demo rule and should be adapted to the business's support policy.
- Review the workflow and test it with non-production data before using it with customers.
