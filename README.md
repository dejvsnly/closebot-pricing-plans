# AI Appointment Setting Bot: What CloseBot Costs Per Message, Which Plan an Agency vs a Sales Team Needs, and When You Need a Voice Agent Instead (Full Plan Table)

CloseBot is an AI appointment setting bot that works in text only, on the SMS and chat channels inside your CRM. It has booked 1.4M+ appointments, handles 150k+ messages a day on infrastructure the company quotes at 99.99% uptime, and you can start on it free without a credit card on a plan you can cancel any month. It will not answer a phone call, and that single fact decides the buy-or-skip question for most readers before price even comes up.

The plan structure is three tiers plus a custom one. Free gives you 100 message credits a month and charges $0.08 a message beyond that. Agency is billed at $0.012 a message and you re-bill it to clients at whatever markup you set. Business sits in between, and its base rate lives on CloseBot's plans page rather than in a public rate card, so budget from the live figure there. The per-message rates below are the part that actually moves your bill month to month.

> **Quick pick:** the Free plan covers testing one workflow on your own leads, 100 messages included, no card needed. Business is for companies pointing the bot at their own sales pipeline. Agency is for anyone reselling setter services, since white-label and re-billing only exist there. Billing is month to month on all of them. 👉 [Check the current CloseBot plan pricing](https://closebot.com/plans?fpr=li87)

## The plans, and what each one actually changes

| Plan | Best for | What's included | Price and billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | One-person businesses and agencies testing the builder | Build and run an agent on your own leads; 100 message credits a month | $0; $0.08 per message past 100; no credit card | [Start free](https://app.closebot.com/register?fpr=li87) |
| **Business** | Companies running their own sales team: real estate, home services, healthcare, coaching, e-commerce | Same agents, channels and integrations as the agency side, pointed at your pipeline instead of clients'; 500 messages included, ceiling can be raised for bulk pricing, overage billed at 2x from your wallet | Base rate displayed on the plans page; month to month | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies selling done-for-you AI setter services | White-label client portal, re-bill all costs, client wallets topped up through your own Stripe account | $0.012 per message, re-billable at your markup; 7-day agency trial | [See Agency pricing](https://closebot.com/plans?fpr=li87) |
| **Growth** | Teams needing SLAs, compliance reviews, quarterly audits or very high volume | Custom | Quoted | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

The feature list CloseBot publishes across its paid tiers includes template libraries (15+, with 50+ extra on the higher tier), unlimited team seats, unlimited training uploads and reply ceilings up to 100k a month. The plans page shows which tier carries which.

Two plan differences matter more than the feature bullets. Re-billing and the white-label client portal exist on Agency only; CloseBot states plainly that the Business plan gives you no view for setting up re-billing or white-labeling. And the message allowance works differently on each side: Business includes 500 messages and charges 2x the per-message rate when you blow past your ceiling, while Agency pays a flat $0.012 and marks it up. If you run client accounts, that markup is your margin, and it is the reason agencies end up on the higher tier even when their volume is small.

## What CloseBot does between a form fill and a calendar slot

Signup takes about two minutes. CloseBot reads your website or business name and generates a first agent for you, you pick the integration type and the channel you want it on, then hit Publish. The company's line is that you can build an AI setter around your sales process in five minutes, and that most teams take their first agent live the same day. The drag-and-drop builder is where the qualification questions, booking goals and objection handling live.

The job it performs is the standard setter loop: engage a new lead immediately, qualify against your criteria, work through objections, follow up, and put the appointment on your calendar, 24/7. All of it happens in text. CloseBot defines its own product as working across "every text-based channel in your CRM," which is worth reading twice if your leads call in.

Where it runs is the flexible part. Native integrations cover HighLevel, HubSpot and CloseBot's own CRM, and a custom stack connects through the API or MCP; the company claims no CRM lock, and everything doable in the UI is doable through the API. It also runs standalone if you have no CRM at all.

The mechanism worth understanding is Smart FAQ. When a lead asks something the agent can't answer, the question gets flagged instead of guessed at. You answer it once, and CloseBot automatically re-contacts every lead who asked that question. There's an API endpoint for it (`POST /smart-faq/answered-followup`, with `faqId` and `leadIds` and an `X-CB-KEY` auth header) so the re-engagement can be wired into your own tooling. Most setters quietly drop the leads they couldn't handle. This one turns each knowledge gap into a follow-up list, which is a real difference in recovered bookings.

Control sits in three places: a testing portal where you run conversations line by line before launch, rollback for changes you regret, and a pause button on any single conversation that needs a human. The bot speaks 40+ languages.

## Text setter or voice setter: the comparison that decides it

| Tool | Channel | What it handles end to end | Published pricing | Where it stops |
| --- | --- | --- | --- | --- |
| **CloseBot** | Text channels inside your CRM | Instant reply, qualification, objection handling, follow-up, booking | Free tier; $0.08/message overage; $0.012/message agency; Business base on plans page | No voice, no inbound calls |
| **Dialpad** | Voice, chat and text on one platform | Books, reschedules, confirms and cancels; carries conversation history across channels into a human handoff | Not published | Sold as part of a broader contact-center platform |
| **Verse.ai** | SMS, webchat, phone | Schedule, reschedule, cancel; CallConnect live-transfers a text thread to a voice agent or your team | Not published | Page content dates to July 2024, so verify current details |
| **Callers.ai** | Voice-first | Calls a lead within 5 seconds of a form submit, ad click or CRM trigger; 26+ languages with mid-call switching | Not published | Voice is the core; messaging covers confirmations and reminders |
| **Rezora IO** | Outbound and inbound voice | Dials new leads, qualifies, books from live availability, retries, writes outcomes back to CRM | $289/month plus 20¢ per conversational minute | Per-minute meter; training depth varies by vertical |

Dialpad's pitch is the one CloseBot structurally cannot match. Scheduling runs on the same platform as your calls and chats, so a booking request draws on the conversation history from yesterday's call, and an escalation to a human carries the full transcript. Its own comparison table marks standalone schedulers as "No" or "Limited" on sharing context and handing off with full context. That's accurate for a text-only tool.

Rezora IO is the only vendor in this group that publishes a number, which makes it the useful benchmark: $289 a month, month to month, plus 20¢ per conversational minute, billed only while the AI is actually talking to a person. Dials, ring time and voicemail are free. It runs 10 languages and 23 voices, supports mid-call language switching and your own ElevenLabs voice ID, and its models are fine-tuned on recorded sales calls. It also references the Harvard Business Review lead-response finding that contacting a lead within an hour makes you nearly seven times likelier to qualify them, which is the same argument every vendor in this category uses for speed.

## What the bill looks like at volume

Run the arithmetic on the two published rate cards and the shape of the cost becomes obvious.

Rezora at 250 conversations a month, averaging four minutes each: 1,000 minutes at 20¢ is $200, plus the $289 platform fee, so roughly $489. A single five-minute booking call lands near $1.

CloseBot at the Agency rate of $0.012 a message: a 30-message qualification thread costs about $0.36. The same 250 threads at 30 messages each is 7,500 messages, or about $90 in message cost. Push that same 7,500 messages through the Free plan's $0.08 overage and you'd be looking at $600, which tells you what the free tier is for. It's a test bed, not a production plan.

Two caveats. Thread length varies with how many qualification questions you stack, so treat 30 messages as an illustration, not a promise. And Business overage is billed at 2x the per-message rate, which I can't convert to dollars without the base rate the plans page displays.

The structural difference is simpler than the math. Text conversations cost cents, voice conversations cost dollars per minute, and voice platforms carry a platform fee on top. CloseBot's comparison table lists exactly one pricing row that survived intact: CloseBot as fixed, HighLevel, HubSpot, SalesApe, BotPress and Appointwise as variable. Only that row is verifiable, so don't read the rest of the table as a clean sweep.

👉 [See what the Business plan includes and what it costs](https://closebot.com/plans?fpr=li87)

## Compliance, and the limits that don't make the homepage

CloseBot is HIPAA and GDPR compliant and names healthcare and dental among its industries. Conversations stay inside your CRM's existing channels, which matters to compliance reviewers because nothing leaves the workflow you already audited. That's a genuine advantage over tools that pull transcripts into a separate system.

The voice vendors publish different compliance stacks because they face different rules. Callers.ai lists SOC 2, HIPAA, GDPR, CCPA and PCI DSS with encryption in transit and at rest. Rezora IO runs consent attestation before a list goes live, mandatory AI disclosure on every call, DNC status handling and a TCPA confirmation step. If you're dialing consumers in a regulated vertical, that checklist decides more deals than any feature comparison.

Reviews are thinner than the marketing suggests. G2 reviewers (page updated late November 2026) praise how quickly and naturally it replies to new leads, the HighLevel integration, the builder, the debug panel, running one bot across multiple subaccounts, and the free tier as an on-ramp. Trustpilot (October 2026) carries complaints about the product being complicated with features that keep changing, and about support responsiveness on a data request. There's no reliable aggregate score I could verify, and the "#1 rated AI Appointment Setter" line on CloseBot's own homepage is the vendor's claim, not a third-party ranking.

## Who should not buy this

If your leads arrive by phone, CloseBot is the wrong tool. It doesn't answer calls, doesn't do inbound voice, and doesn't hand a caller to a human. Dialpad or a voice-first agent covers that.

If you run a contact center where scheduling has to share context with call recordings, call routing and queue workflows, a text setter bolted onto your CRM won't get you there.

If your vertical buys on the phone rather than in a text thread, the voice tools are built for that conversation and CloseBot isn't. Mortgage, insurance, collections and anything with a live quote on the call all sit closer to the voice side.

If you have no CRM and no intention of getting one, CloseBot does run standalone, but the value of a setter that writes conversations back into your pipeline drops when there's no pipeline to write into.

## Questions people ask before signing up

**Can I white-label and resell it?** Yes, on the Agency plan. White-label client portal, re-bill all costs, client wallets funded through your Stripe account, your markup is your profit. The Business plan doesn't include the re-billing view. CloseBot runs a 7-day agency trial so you can see the client-facing setup before committing.

**What languages does it handle?** 40+. CloseBot's own explanation is that it harnesses the same underlying models as Claude and ChatGPT, so if those work in your language, this will.

**Do I need a credit card to start?** No. Free to start, no credit card, no lock-in.

**Can I cancel?** Plans run month to month, and you can upgrade, downgrade or cancel at any time. There's no published refund window beyond that, so treat cancellation as the exit path rather than a money-back guarantee.

**Which CRMs does it connect to?** HighLevel, HubSpot and CloseBot's native CRM out of the box, plus a custom stack through the API and MCP. Standalone works with no CRM at all.

**Is the free plan a trial?** It's a real plan with a 100-message monthly ceiling and pay-as-you-go at $0.08 after that. It's sized for low volume and low complexity, which is exactly why most people outgrow it rather than cancel it.

## How to decide, in one pass

Agencies reselling setter services go to Agency, because white-label and re-billing only exist there and the $0.012 message rate is designed to be marked up. A company with its own sales team and a text-heavy lead flow goes to Business, starting with the 500-message allowance and raising the ceiling only when the overage math says bulk pricing wins. Anyone still deciding whether a text setter fits their funnel should sit on Free for a month with real leads and count how many conversations the agent actually finishes.

Two things to confirm on the page before you pay: the current Business base rate, since that's the number this article won't quote for you, and whether your CRM's channels are text-based, because a voice-first lead flow needs a different product entirely.

👉 [Compare CloseBot's plans and pick your starting tier](https://closebot.com/plans?fpr=li87)
