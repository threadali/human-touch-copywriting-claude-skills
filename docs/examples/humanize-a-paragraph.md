# Worked example. Humanize one paragraph

One request in a fresh Claude Code session with this plugin loaded and no other setup. Claude loaded the `humanize-ai-text` skill and returned the answer below. Nothing in it was edited afterwards. The email tool is made up for the example.

## The request

```
Humanize this paragraph for the home page of a small email tool. Keep the meaning.

"In today's fast-paced digital landscape, email marketing isn't just a channel — it's a relationship. Our platform leverages cutting-edge AI to deliver seamless, personalized, and impactful campaigns that truly resonate. The result? Higher engagement. Studies show that personalized emails drive significantly better outcomes. Whether you're a startup, a growing business, or an enterprise, we empower you to unlock your full potential. Ultimately, it's not about sending more emails. It's about sending the right ones."
```

## What came back

Here's the rewrite. I kept each of the original's points: email is about the relationship, AI personalizes campaigns, engagement goes up, research supports it, it works for any size of business, and better emails matter more than more emails.

> Email marketing works best when your readers feel you know them. [Product] uses AI to tailor each campaign to the people receiving it, so more of them open and click. Research shows that personalized emails do better than generic ones [add source]. That holds for a new startup, a growing business or a large company. Send fewer emails, and make them the ones people want to read.

**What changed**

| Before | After | Why |
|---|---|---|
| "In today's fast-paced digital landscape" | cut | Stock opener that says nothing |
| "isn't just a channel — it's a relationship" | "works best when your readers feel you know them" | Says the point directly instead of setting up a contrast |
| "leverages cutting-edge AI to deliver seamless, personalized, and impactful campaigns that truly resonate" | "uses AI to tailor each campaign to the people receiving it" | Stock AI words and a habitual list of three |
| "The result? Higher engagement." | "so more of them open and click" | Removes the question-and-reveal and names what engagement means |
| "Studies show… significantly better outcomes" | "Research shows… do better [add source]" | The claim had no source. I kept it but marked the gap |
| "we empower you to unlock your full potential" | cut | Empty promise |
| "Ultimately, it's not about… It's about…" | "Send fewer emails, and make them the ones people want to read." | Same meaning without the "not X, it's Y" closing line |

**Needs you**
- **A source for the research claim.** Link a real study, or cut that sentence. If you have your own numbers, like average open rates, use those instead; they're stronger.
- **"Large company" may not fit.** You called this a small email tool. If big companies aren't really your customers, the line weakens your pitch to the small businesses you do serve. I'd cut it to "a new startup or a growing business."
- **The product name** goes where it says [Product].
