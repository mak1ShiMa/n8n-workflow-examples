# n8n workflow examples

Two sanitized exports of production-style n8n workflows I built. Credentials, IDs, client names and people are removed or replaced with placeholders. Nodes that use credentials show a generic name and need to be re-linked after import.

| Workflow | What it does |
|---|---|
| [linkedin-reply-agent](linkedin-reply-agent) | Classifies LinkedIn replies, updates the CRM, drafts answers with a RAG agent and sends them only after a human approves in Slack |
| [lead-gen-pipeline](lead-gen-pipeline) | Turns an ICP form into scored and pitched leads in Notion and Monday.com, with rate guards on every Apollo call |

## How to use

1. In n8n choose **Import from file** and pick a `workflow.json`.
2. Create the credentials listed in that folder's README and attach them to the nodes.
3. Replace every `YOUR_...` placeholder (sheet IDs, database IDs, Slack IDs and so on).
4. Run it with test data before activating. Both workflows are exported inactive.

These are examples to learn from and adapt, not plug-and-play products.

## About

Built by [Max Komisarov](https://www.upwork.com/freelancers/~012ec39749fe3bdac4), n8n and AI automation engineer. [LinkedIn](https://www.linkedin.com/in/max-wellian/)
