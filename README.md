# n8n Inbox Triage

An n8n workflow that sorts incoming Gmail inquiries and records the results in Google Sheets. It skips duplicates, logs existing-client messages separately, and sends Telegram alerts for new leads. Inquiries that the classifier is unsure about go to a manual review queue.

[![n8n workflow canvas showing email intake, deduplication, classification, and routing](n8n-workflow.png)](n8n-workflow.png)

## Test run

The workflow processed **13 sample inquiries**. It sent **4 Telegram alerts** for leads and flagged **1 inquiry** for manual review.

| Routing result | Inquiries |
| --- | ---: |
| New leads | 4 |
| Technical requests | 2 |
| Spam | 4 |
| Existing clients | 2 |
| Manual review | 1 |
