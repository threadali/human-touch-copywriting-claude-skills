# File formats

Plain markdown, newest entry at the bottom. Numbers never get reused.

## feedback-log.md

```
## 031  2026-03-14
Said      "dont start with a question, I hate that"
About     blog intro, pricing guide
Changed   opening line rewritten as a direct answer
Scope     guess, this project
Status    new
```

Status values are `new`, `seen once`, `one off`, `approved (R-012)` and `rejected (reason)`.

## proposed-rules.md

```
## Waiting

### R-012  Never open a section with a question
Would change   rules.md, this project
Evidence       entries 031 and 044
Before         "Wondering what a retainer costs?"
After          "A retainer costs between 800 and 2,500 a month."
Clash          none
Decision       waiting

## Decided

### R-009  No exclamation marks   approved 2026-03-02
### R-010  Ban the word "affordable"   rejected 2026-03-02, reason "fine in ads"
```

## rules.md

```
| No | Rule | Applies to | Approved |
|---|---|---|---|
| R-009 | No exclamation marks | everything | 2026-03-02 |
| R-012 | Never open a section with a question | this project | 2026-03-15 |
```

## banned-words.md

```
| Word or phrase | Write instead | Rule | Approved |
|---|---|---|---|
| leverage (as a verb) | use | R-004 | 2026-02-20 |
```

## patterns.md

```
| Observation | Quote | Source | Date | Seen in |
|---|---|---|---|---|
| Opens with the price, then the condition that changes it | "Most kitchens cost 9 to 14 thousand." | competitor guide on kitchen costs | 2026-03-10 | 1 article |
```
