# n8n Automation Portfolio

A collection of practical n8n workflow demos using local AI, Google Sheets, forms, and email notifications.

## Projects

| Workflow | Description |
|---|---|
| [AI Customer Support](workflows/support-workflow.json) | Uses an approved FAQ to answer customer questions, logs tickets, and escalates unmatched or sensitive requests to a human. |
| [AI Lead Qualification](workflows/lead-workflow.json) | Extracts a lead's need, timeline, and budget, assigns a priority, saves the lead, and alerts on high-priority enquiries. |
| [Receipt to Google Sheets](workflows/receipt-workflow-v2.json) | Extracts receipt data with a local vision model, checks key fields and totals, then saves the result for review. |
| [Order Automation](workflows/order-workflow.json) | Collects order details, validates them, generates an order reference, saves the order, and emails confirmation for valid orders. |

## Technologies

- n8n
- Ollama (local AI model)
- Google Sheets
- Forms and webhooks
- Email notifications

## Import and configure

1. Download a workflow JSON file from the `workflows/` folder.
2. In n8n, select **Import from File**.
3. Configure your Google Sheets and email credentials.
4. For AI workflows, ensure Ollama is reachable from n8n and the model referenced in the workflow is installed.
5. Configure spreadsheet IDs, sheet names, sender addresses, and recipient addresses before testing.

## Notes

These are demonstration workflow exports, not hosted services. Credentials and environment-specific values are intentionally not included. Test with sample data and review each workflow before using it in production.
