# Hospitality moments

Every artifact closes its research with one hospitality moment: a specific thing they did not ask for, which proves we listened and understand their product. Service answers what they asked. Hospitality is what they will tell someone about, like the street hot dog Eleven Madison Park served a table midway through a tasting menu because the guests said it was the one New York food they had not eaten. Fit beats spend. A moment built from their own words outranks any gift.

Main owns it at Step 5, working from the digests. `internal-context` returns the transcript and Slack signals. Main fetches their changelog or blog itself. An opted-out account gets none.

## Understand them first

A gesture that misreads their business is worse than none. Before picking one, state in one "What they're building" line:

- **What the product does, for whom, and how it makes money**, from clicking through the public pages the site scan found (homepage, pricing, docs). Never sign up or create an account.
- **What shipped in the last 90 days**, from their changelog, blog or launch posts.
- **The one metric the business lives on** (activation, conversion, retention, GMV, LLM cost per user), and the PostHog read that would answer it today, or what is missing for one to.

## Signals

Scan what the run already read. Quote each hit with its source and date.

| Source | Look for |
|---|---|
| Gong transcripts, `conversation-history`, booking answers, `support-tickets`, `survey-feedback` | A book, tool, talk, conference or person they named. Something they want to learn or build. A frustration outside PostHog. A milestone they volunteered |
| `posthog-ai-chat`, `docs-viewed`, `mcp-intents` | A question they asked and never got answered. A how-to they keep reopening |
| Their site, changelog, blog | A launch, a new product line, a milestone, a hiring push on a role PostHog serves (growth, data, a first PM) |
| Stack and usage (`org-universe`, site scan, event mix) | A framework or tool PostHog has a snippet, template or integration for that they have not set up. A dashboard their events obviously support and they lack |

## Gestures, free first

| Cost | Gesture | Who acts |
|---|---|---|
| Free, in the draft | Build what they would ask for next: a dashboard or insight on their own event names, a snippet for their stack, a notebook prompt aimed at their metric, the answer to a question they asked PostHog AI, the doc, talk or repo they said they wanted | The draft |
| Free, from the sender | Congratulations on a launch that name what shipped. A short walkthrough recorded on their own data. An intro to the PostHog engineer behind the product they push hardest | Suggested to the sender |
| Small spend | The book they mentioned. PostHog merch through `/merchrequest` (the [merch store handbook page](https://posthog.com/handbook/company/merch-store)). A handwritten card | Suggested to the sender, who approves it. The skill never orders, sends or promises it |

## Rules

- **Pick one moment for this account, traced to a quoted signal.** With no signal, write `Hospitality moment: none found` and list what was scanned. Never fall back to a generic gift.
- **Build only on what they told PostHog or published as a company.** Leave out personal social media, family, and anything that reads as being watched.
- **Money, a colleague's time and an intro are suggestions outside the code fence** (`voice.md`, never commit the sender). An intro to another customer happens only after both sides agree, and the draft never names that customer.
- **Never repeat a gesture** that `conversation-history` or the notes show was already made.
- **The brief names where the signal came from. The draft never says how we know** (`voice.md`, nothing internal).

## Where it surfaces

- **Email**: one line after the draft, outside the fence: `**Hospitality moment:** <gesture>, because <quoted signal, source, date>. <cost, who acts>`. A free in-draft gesture may also ride the email as one topic block, which does not count against the lever cap.
- **Call prep and account brief**: a `## Hospitality moment` section after "Their likely questions", carrying the "What they're building" line and the same moment line.
