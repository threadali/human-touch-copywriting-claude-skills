# The copywriting agent team

Five Claude Code agents that work like a small copy team. You talk to the `creative-director`. It restates your brief, plans the work, hands each part to the right specialist, checks what comes back and gives you one result. Nothing is sent, published or changed outside your project without your yes.

| Agent | What it does | Skills it uses |
|---|---|---|
| `creative-director` | Leads the job, plans, checks and returns one result | `copy-qa`, plus any skill for small jobs |
| `brand-voice-strategist` | Builds the voice profile from your real writing | `brand-voice`, `voice-memory` |
| `messaging-strategist` | Decides what to say from customer language and proof | `voice-of-customer`, `messaging-framework` |
| `conversion-copywriter` | Writes pages, landing pages and headlines | `copywriting`, `landing-page-copy`, `headline-writing` |
| `copy-editor` | Edits, removes AI tone, logs corrections, grades drafts | `copy-editing`, `humanize-ai-text`, `voice-memory`, `copy-qa`, `post-quality-gate` |

## The order of work

```mermaid
flowchart LR
  A[Voice] --> B[Message]
  B --> C[Write]
  C --> D[Edit]
  D --> E[Check]
  E --> C
```

Voice and message come first because a writer with neither produces generic copy. Editing and checking come last and are done by someone other than the writer.

## How to start

Ask the lead in plain words. "Use the creative-director agent to rewrite my homepage. Here are three emails I wrote and the current page." For a small job you can skip the team and ask for a skill by what you need, such as "humanize this paragraph".
