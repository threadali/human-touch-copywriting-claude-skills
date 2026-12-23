---
name: humanize-ai-text
description: Rewrite AI sounding text so it reads like a person wrote it without changing what it says, or scan a draft and report every AI writing tell with the quoted line and the fix. Use when asked to humanize this, make it sound human, make it less AI, remove AI slop, de-AI this text, does this sound like ChatGPT, find the AI tells, or clean up a draft written with ChatGPT, Claude or Gemini, even when it is one short paragraph. Load it before rewriting, because it holds the list of 40 tells to check. It makes the writing better and does not promise to beat AI detectors.
metadata:
  version: 1.0.1
---

# Humanize AI text

Readers spot machine writing by its habits. The same contrast in every paragraph, the same three item lists, the big empty closing line. This skill names each habit it finds, quotes the line, and either reports it or rewrites the draft so the habit is gone and the meaning is untouched.

**Source.** Built from the working method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)) on client work.

## Two jobs
- **Scan.** The person asks whether a draft sounds like AI, or asks to find, flag or audit. Report the tells and stop. Offer the rewrite afterwards.
- **Rewrite.** The person asks to humanize, fix or clean up. This is the default.

With no draft, ask for it. If it is unclear where the text will appear, ask one question about the reader and the place.

## 1. Read before touching anything
Read the whole draft. Write down its point in one sentence. Then note what belongs to the writer and must survive. Their vocabulary, their bluntness, their jokes, their doubts, their odd turns. If a confirmed profile from `brand-voice` exists, that is the target voice. If there is none, the target is the writer's own voice at its clearest, never a generic polished one.

## 2. Find the tells
Check the draft against `references/ai-tells.md`. It groups the tells by where they live.

| Level | Examples of what to look for |
|---|---|
| Words | Stock AI vocabulary, empty intensifiers, stacked synonyms |
| Sentences | The "not this, but that" contrast, a colon before a dramatic reveal, trailing "ing" clauses that pretend to explain |
| Paragraphs | Warm up openers, lists of three by habit, a closing line that tries to sound wise |
| Whole piece | Every section the same shape, a summary that repeats the piece, the same rhythm all the way down |
| Substance | Claims with no source, importance announced and never shown, sentences that would fit any subject |
| Format | Bold scattered for emphasis, emoji in headings, bullets where two sentences would do |

One tell alone proves nothing. People write these too. Count how many and how often.

## 3. Rewrite with the lightest hand that works
- Fix the tells, the errors and the unclear lines. Leave strong human sentences alone.
- State the point directly where a contrast or a setup was doing the work.
- Swap a vague line for the specific fact only when the fact is in the draft or the person supplied it. If it is missing, keep the line plain and list the fact under Needs you.
- Repeat the right word. Do not rotate through synonyms for style.
- Vary sentence length where the rhythm is mechanical, and nowhere else.
- End on the last concrete point. Delete the wise sounding last line and do not replace it with a better one.
- Keep hedges that show real doubt. "I think" is honest when the writer is not sure.

## 4. Check the result
Scan the rewrite once more against the same list. A rewrite often trades one tell for another. Fix what remains, then stop. One further pass at most.

## Rules
- The meaning does not change. No new claims, numbers, examples or opinions.
- Never guess whether a person or a machine wrote the text and never give a percentage. Named, quoted tells are evidence the person can check. A score is a guess.
- Never promise the text will pass a detector. Detectors guess too, and writing for them makes writing worse.
- Do not add mistakes, slang or filler to seem human.
- Quotations, code, product names and legal wording are left as they are.
- If the draft is schoolwork or anything submitted under a rule about AI use, say plainly that hiding AI use is the person's call and their risk, then help.

## Output format
**Scan.** A table with the quoted line, the tell, and the fix in a few words. Then the count by level and the three changes that would help most. No rewrite.

**Rewrite.** The full rewritten draft. Then What changed, eight rows at most, each with before, after and the tell removed. Then Needs you, the facts or sources only the writer can supply.
