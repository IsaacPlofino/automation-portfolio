# Bakery inbox classifier (Week 1 practice)

An AI prompt that reads one customer email for a fictional bakery and returns a fixed 5-field JSON object (category, urgency, summary, reply_needed, needs_review), so a workflow can route emails later.

| Folder | What's inside |
|---|---|
| `prompts/` | The classifier prompt |
| `sample-data/` | 10 fictional test emails |
| `tests/` | Hand-made answer key and test results |

Status: in progress. Next step: move the prompt into n8n with JSON validation and a needs-review fallback.
All emails are fictional sample data.
