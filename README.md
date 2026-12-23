# Human Touch · Claude Copywriting Skills and Agents

Claude copywriting skills for Claude Code that make AI writing sound like a person. You get 11 skills and 5 agents to build your brand voice, plan your messaging, write website and landing page copy, humanize AI text and check every draft before it ships. Install once and ask in plain words.

[![License MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange.svg)](#install-in-60-seconds)
[![Skills 11](https://img.shields.io/badge/skills-11-brightgreen.svg)](#the-11-copywriting-skills)
[![Agents 5](https://img.shields.io/badge/agents-5-brightgreen.svg)](#the-copywriting-agent-team)

**Who it is for.** Founders, marketers, freelancers and agencies who write with Claude and are tired of copy that reads like every other AI draft.

**What you get.**

- A brand voice profile built from your own writing, with a quoted line behind every habit
- A one page messaging framework with positioning, a value proposition and proof for every claim
- Website copy and landing page copy that says one thing to one reader and asks for one action
- Headline, hook, tagline and button options from different angles, with a pick and the reason
- A humanizer that finds 40 AI writing tells, quotes each one and rewrites without changing your meaning
- A memory of every wording correction you give, so you never say it twice
- A pass or fail check before anything ships, and nothing published without your yes

## Install in 60 seconds

In Claude Code run

```
/plugin marketplace add threadali/human-touch-copywriting-claude-skills
/plugin install human-touch-copywriting@human-touch-copywriting
```

Then just ask. "Humanize this paragraph", "Build my brand voice from these three emails" or "Write landing page copy for my free roof inspection ad". Claude picks the right copywriting skill by itself.

Prefer plain files? Copy the skills and agents into your Claude folder instead.

```
git clone https://github.com/threadali/human-touch-copywriting-claude-skills
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r human-touch-copywriting-claude-skills/skills/* ~/.claude/skills/
cp human-touch-copywriting-claude-skills/agents/*.md ~/.claude/agents/
```

## The 11 copywriting skills

The skills follow the order a good copy team works in, so the output of one is the input of the next.

```mermaid
flowchart LR
  A[Voice] --> B[Message]
  B --> C[Write]
  C --> D[Edit]
  D --> E[Check]
  E --> C
```

### Brand voice and tone of voice skills

| Skill | Ask it to |
|---|---|
| `brand-voice` | Build a voice profile from your real writing so every draft sounds like you |
| `voice-memory` | Remember each wording correction and turn repeats into rules you approve |

### Messaging and customer research skills

| Skill | Ask it to |
|---|---|
| `voice-of-customer` | Pull the exact words customers use from reviews, calls and tickets, sorted for copy |
| `messaging-framework` | Put positioning, value proposition, three pillars and objection answers on one page |

### Website copy and landing page copy skills

| Skill | Ask it to |
|---|---|
| `copywriting` | Write a homepage, about, service, product, feature or pricing page with one clear action |
| `landing-page-copy` | Write one campaign page that matches the ad or email that sends the visitor |
| `headline-writing` | Write headlines, hooks, taglines and button text from different angles and pick the best |

### Humanize AI text and copy editing skills

| Skill | Ask it to |
|---|---|
| `humanize-ai-text` | Rewrite AI sounding text so it reads like a person, or list every AI tell with the fix |
| `copy-editing` | Edit existing copy in seven passes and show each change with its reason |

### Copy review skills

| Skill | Ask it to |
|---|---|
| `copy-qa` | Grade page, ad or email copy before it ships and return ship, fix or rewrite |
| `post-quality-gate` | Check a LinkedIn, X or Reddit post for facts, AI tells and repetition before you approve it |

## The copywriting agent team

Talk to `creative-director`. It restates your brief, plans the job and hands parts to the `brand-voice-strategist`, the `messaging-strategist`, the `conversion-copywriter` and the `copy-editor`, then checks their work and gives you one answer. More in [docs/agent-team.md](docs/agent-team.md).

## A worked example

One request in a fresh Claude Code session with this plugin loaded and no other setup.

```
Humanize this paragraph for the home page of a small email tool. Keep the meaning.

"In today's fast-paced digital landscape, email marketing isn't just a channel — it's a relationship. Our platform leverages cutting-edge AI to deliver seamless, personalized, and impactful campaigns that truly resonate. The result? Higher engagement. Studies show that personalized emails drive significantly better outcomes. Whether you're a startup, a growing business, or an enterprise, we empower you to unlock your full potential. Ultimately, it's not about sending more emails. It's about sending the right ones."
```

Claude loaded `humanize-ai-text` and returned this rewrite. Nothing was edited afterwards.

> Email marketing works best when your readers feel you know them. [Product] uses AI to tailor each campaign to the people receiving it, so more of them open and click. Research shows that personalized emails do better than generic ones [add source]. That holds for a new startup, a growing business or a large company. Send fewer emails, and make them the ones people want to read.

Four of the seven rows from its list of changes.

| Before | After | Why |
|---|---|---|
| "isn't just a channel — it's a relationship" | "works best when your readers feel you know them" | Says the point directly instead of setting up a contrast |
| "leverages cutting-edge AI to deliver seamless, personalized, and impactful campaigns that truly resonate" | "uses AI to tailor each campaign to the people receiving it" | Stock AI words and a habitual list of three |
| "The result? Higher engagement." | "so more of them open and click" | Removes the question-and-reveal and names what engagement means |
| "Ultimately, it's not about… It's about…" | "Send fewer emails, and make them the ones people want to read." | Same meaning without the "not X, it's Y" closing line |

It also listed what it needed from the writer. A source for the research claim, the product name, and a question about whether large companies are really the customer. The full output is in [docs/examples/humanize-a-paragraph.md](docs/examples/humanize-a-paragraph.md). The email tool is made up for the example.

## How it behaves

Every skill restates your brief, works from the facts you give it, and marks a missing proof as "needs proof" instead of making one up. Suggestions stay suggestions until you confirm them. Your corrections become rules only after you approve them. Nothing is published, posted or sent for you.

## FAQ

### How do I make AI writing sound human?

Take out the habits that give it away and put back what only you know. The `humanize-ai-text` skill checks a draft against 40 named tells, such as the "it's not this, it's that" contrast, the list of three and the wise sounding last line. It quotes each one, rewrites the draft and lists the facts it needs from you. Then `brand-voice` keeps new drafts in your own style.

### Can Claude write in my brand voice?

Yes, when it has a profile to follow. Paste three or more things you wrote yourself and ask for a brand voice profile. The skill records your sentence length, your openings, the words you use and the words you never use, each with the line that proves it. You confirm it once and every later draft follows it.

### Will this get my text past AI detectors?

No promise is made. Detectors guess, and writing to beat them makes writing worse. These skills remove the patterns that readers notice and keep your meaning, which is the part that matters to a customer.

### Is Claude good for copywriting?

It is good at drafting fast and poor at knowing your customer, your proof and your voice unless you give them to it. These skills make Claude ask for those three things first, write from them, and flag what is missing.

### Does it fix drafts written with ChatGPT or Gemini?

Yes. The editing skills work on any text you paste, whichever tool wrote it.

### What are Claude skills and how do I install them?

A skill is a folder with a `SKILL.md` file that tells Claude how to do one job. Claude reads the short description of each skill and loads the full method only when your request needs it. Install this set with the two plugin commands above or copy the folders into `~/.claude/skills`.

### Does it work outside Claude Code?

The plugin install is for Claude Code. Each skill is a standard `SKILL.md` folder, so the same folders work anywhere Claude skills are supported. The agents need Claude Code.

### Which skill should I start with?

Start with `brand-voice` if you have writing of your own to paste. Start with `humanize-ai-text` if you have a draft that sounds like a machine. If the job is bigger, ask the `creative-director` agent and it will plan the order.

### Is it free?

Yes. The skills are MIT licensed. You only need your own Claude plan.

## More Claude skills from Rank Arrow

All sets install the same way and work together. The hub that lists them all is [Rank Arrow · Claude Skills](https://github.com/threadali/rankarrow-claude-skills).

| Skill set | What it helps with |
|---|---|
| [Page One](https://github.com/threadali/page-one-seo-claude-skills) | SEO from first audit to page one |
| [Answerable](https://github.com/threadali/answerable-aeo-claude-skills) | AEO and getting named in AI answers |
| [SEO Agency Autopilot](https://github.com/threadali/seo-agency-autopilot-claude-skills) | Running an SEO agency day to day |
| [Converted](https://github.com/threadali/converted-cro-claude-skills) | Conversion rate optimisation |
| [Inbox Ready](https://github.com/threadali/inbox-ready-email-claude-skills) | Email marketing |
| [Feed Worthy](https://github.com/threadali/feed-worthy-social-claude-skills) | Social media content |
| [Click Magnet](https://github.com/threadali/click-magnet-ads-claude-skills) | Paid ads |
| [Press Worthy](https://github.com/threadali/press-worthy-pr-claude-skills) | Digital PR and earned coverage |
| [Pipeline Full](https://github.com/threadali/pipeline-full-sales-claude-skills) | Sales |
| [Measured](https://github.com/threadali/measured-analytics-claude-skills) | Analytics and tracking |
| [Scroll Stopper](https://github.com/threadali/scroll-stopper-video-claude-skills) | Short video |
| [Pixel Perfect](https://github.com/threadali/pixel-perfect-design-claude-skills) | Design |
| [Ship It](https://github.com/threadali/ship-it-webdev-claude-skills) | Web development |
| [Fast Lane](https://github.com/threadali/fast-lane-performance-claude-skills) | Web performance and Core Web Vitals |
| [Locked Down](https://github.com/threadali/locked-down-security-claude-skills) | Security |

## Why I built this

I run a marketing agency and my team writes with Claude every day. The drafts were fast and they all sounded the same. These are the checks we use so the copy sounds like the client and says something a competitor could not say.

## Contributing

Ideas and fixes are welcome as issues or pull requests. Please follow the [Contributor Covenant](https://www.contributor-covenant.org/). Report security problems privately through GitHub security advisories.

## Credits

Made by Ali Sheikh. [Rank Arrow](https://rankarrow.com) · [LinkedIn](https://www.linkedin.com/in/thread-ali/) · [YouTube](https://www.youtube.com/@AliSheikhSEO) · [Facebook](https://www.facebook.com/AliSheikhSEO/)

**License** [MIT](LICENSE)
