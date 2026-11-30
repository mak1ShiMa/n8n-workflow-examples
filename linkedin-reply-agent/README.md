# Reply triage agent (classify, RAG draft, human approval)

Handles replies to LinkedIn outreach. Every reply is classified and the CRM is updated. Replies that need an answer get two AI drafts, and a person approves or edits one in Slack before anything is sent.

## Problem

SDRs spend a lot of time sorting replies and writing similar answers. Fully automatic sending is risky, so the AI drafts and a human decides.

## Flow

```mermaid
flowchart TD
  A[Reply webhook] --> B[Extract fields, wait]
  B --> C[Claude classifies reply]
  C --> D{Class}
  D -->|Positive, Later, Negative, Referred| E[Apollo: update contact stage]
  D -->|Neutral| F[Log to Google Sheet]
  E --> G[Merge]
  F --> G
  G --> H[Route to Slack channel and SDR group]
  H --> I{Text Classifier}
  I -->|AI can answer| J[Load rules, chat history, build timeline]
  J --> K[RAG agent: knowledge base, web search, memory]
  K --> L[Two drafts]
  L --> M[Slack: review form with edit, score, approve or decline]
  M --> N[Send via HeyReach, log feedback, update memory]
  I -->|Needs a person| O[Slack: escalate, human writes reply]
  O --> N
```

## How it works

- **Classification:** a Claude call labels each reply as positive, negative, neutral, later or referred. Each label maps to a contact stage update in Apollo, or a sheet log for neutral replies.
- **Routing:** a code node maps the sender to a team, a Slack channel and a Slack user to mention. Unknown senders fall back to a shared channel. The Text Classifier then decides between the AI path and four human-escalation reasons.
- **Draft agent:** an AI agent with a vector knowledge base (Supabase, Cohere reranker), web search (Tavily) and Postgres chat memory returns a structured output with two drafts: one from the knowledge base, one from web search.
- **Human in the loop:** Slack send-and-wait shows both drafts in a form. The reviewer edits, picks one, scores both and approves or declines. Nothing is sent before approval.
- **Feedback:** scores and edit comments go to a Google Sheet. Approved text is sent through the HeyReach account of the matching team.

## Credentials needed

Anthropic, OpenAI (embeddings), Supabase, Postgres, Cohere, Tavily, Google Sheets, Slack, an Apollo API key (header auth) and one HeyReach API key per team (header auth).

## Setup notes

- Webhook path is `linkedin-reply`. Point your HeyReach reply webhook at it.
- Replace the `YOUR_...` placeholders: Apollo stage IDs, Google Sheet IDs, Slack channel and user IDs.
- Sender names in the code nodes are placeholders (`sender a1`). Put your real sender names there, lowercase.
- The AI path expects a Postgres table `reply_rules` (`team_name`, `rules_text`), the standard n8n chat memory table `n8n_chat_histories`, and a Supabase knowledge base you populate yourself.
- Two teams (A and B) are included as an example. Add a branch to each Switch node, plus HeyReach send and history nodes, for every extra team.
