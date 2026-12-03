# HubSpot Two Way SMS AI: What the Native Add-On Covers, What CloseBot Adds, and Which of Its Three Plans You Need (Full Comparison Table)

HubSpot's own SMS documentation describes a sending tool. You register a number, buy the Marketing SMS Add-On (the HubSpot product catalog lists it at $75 per month), then push messages out of Marketing Hub to contacts who are marketing contacts, have given explicit consent, and have a US number starting with +1 and running 11 digits. Nothing in that documented flow covers a reply arriving in a shared inbox, an AI answering it, or an appointment appearing on a rep's calendar.

That gap is what people mean when they search for hubspot two way sms ai, and it is why apps like CloseBot exist. Below you'll find what CloseBot's three plans include, how its agent qualifies and books inside HubSpot, where it depends on HubSpot's own SMS channel, and how four competing apps differ on the points that decide a purchase.

> **Quick pick:** most readers should start on CloseBot's Free plan (100 messages a month included, no commitment), move to Business once one agent is producing booked appointments, and only look at Agency if you resell done-for-you agents to clients. Business and Agency plan fees are not published on the pages reviewed here; the in-app subscription screen shows them.
> 👉 [See CloseBot's current plans and prices](https://closebot.com/plans?fpr=li87)

## The three CloseBot plans, side by side

| Plan | Who it fits | Messages and usage | Price and billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | One simple agent, low volume, testing the water | 100 messages a month included; $0.08 per message beyond that | $0, no commitment | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | A single business running its own agents | Message costs included up to your limit, with wallet-based overage protection past it | Plan fee shown in the in-app subscription screen; not published on the pages reviewed | [See the Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you agents to resell | Per-message rate billed to you and re-billed to clients at your markup; one user included, $5 per additional user | Plan fee in-app, monthly or annual toggle; 7-day trial; per-message rate quoted as $0.006 in CloseBot's docs and $0.012 on its plans page | [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things about that table are worth stating plainly. First, the base subscription for Business and Agency is not printed on the public pages I could verify, so treat any number you see quoted elsewhere as unconfirmed until the in-app screen shows it. Second, the agency per-message rate differs between two CloseBot properties: the help documentation says $0.006 per message, the plans page says a flat $0.012 that agencies re-bill. If you're building a reseller margin, confirm which one applies to your account before you quote a client.

The Agency tier also carries the compliance and support bullets that Business does not: HIPAA compliance, quarterly audits, a 99.998% uptime claim, priority support, 50+ templates, advanced analytics, and the white-label and re-billing views that make client billing possible at all.

## What HubSpot's native SMS covers, and where the flow ends

HubSpot's SMS tool is a marketing send. The prerequisites are strict and worth reading before you plan anything around it:

- **A registered number approved for marketing**, plus the Marketing SMS Add-On or the Marketing SMS Short Code Add-On.
- **Recipients must clear four gates at once:** set as a marketing contact, explicit consent to receive SMS, opted into that SMS subscription type, and holding a US number that starts with +1 and contains 11 digits. The number has to sit in the *Mobile phone number* or *Phone number* property, and mobile wins when both are populated.
- **Opt-out text is mandatory.** HubSpot includes "Text STOP to opt out." by default and lets you reword it, but the message must carry opt-out language.
- **Quiet hours run 8PM to 8AM in the contact's time zone by default.** HubSpot's own page advises against switching the restriction off, because doing so can put you in violation of SMS sending laws.
- **Scheduling has three modes:** send now, scheduled for later, or as part of a workflow. Pick contact time zone and the send staggers across 24 hours; contacts with no time zone get treated as if they were in your account's time zone.
- **Archiving a scheduled SMS does not cancel it.** You have to hit *Cancel send* on the performance page or delete the message. This is the mistake that produces a batch of texts nobody meant to send.

The editor is more capable than people expect: an AI icon generates copy from a prompt, personalization tokens and emoji and links go in, and you can preview character count and message segments before sending. You can also export SMS dashboard data as CSV, XLS, or XLSX to your inbox. HubSpot's page carries a last-updated date of September 29, 2026.

What that documentation does not describe is an inbound conversation: no shared reply inbox, no AI answering a lead who texts back, no booking step. That is a description of what this particular document covers, not proof that HubSpot has no two-way capability anywhere in the platform. It does tell you where the out-of-the-box path runs out for a sales team.

## How CloseBot handles the reply and the booking

CloseBot is a text sales agent, not a voice product. It runs on the text channels your connected CRM already owns, which in practice means SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp. If you need voice, you run a voice provider alongside it and let CloseBot read the transcripts from contact fields.

The build surface is a drag-and-drop job flow arranged around an Agent Node:

- **Branching.** True/False and Switch actions route a conversation down one of two or many paths, either by comparing contact fields or by letting the AI pick the path from what has been said so far.
- **Objectives.** The agent gathers details against a confidence threshold and a maximum number of attempts, so it stops asking instead of looping.
- **Follow-up cadences.** Up to four per job flow, each with its own timing and extra instructions, and the agent can move a lead between cadences based on behaviour. A reply resets the rules, and sends respect your source's follow-up windows, so nobody gets a message at 2am or on a Sunday.
- **Tools that act in the CRM.** Agents check calendar availability, book, cancel and reschedule on HubSpot calendars, update contact fields, add HubSpot list memberships, and send an email a contact asks for. Custom tools and webhooks connect the agent to systems outside HubSpot.
- **Knowledge.** Each source has a library filled with training uploads and scraped pages. Smart FAQ watches for questions the library can't answer, tells the lead it will find out, and turns the owner's reply into a new or updated knowledge document tied to that source.

CloseBot's own materials cite one reactivation case: Eric McAvoy ran a sprint against 200 to 300 dormant TikTok leads and reported roughly $1,000 in added MRR off $1 of ad spend. That's a vendor-published figure, not an independent measurement, and it describes database reactivation rather than cold outreach.

Worth knowing before you build: a third-party feature review rates CloseBot's human-oversight and guardrail controls as partial rather than full. The practical control you have is toggling individual tools on and off per agent, plus the confidence thresholds on objectives. If your compliance team needs approval-before-send on every outbound message, that isn't the documented default here.

👉 [Build a free agent and test it against your own HubSpot calendar](https://closebot.com/plans?fpr=li87)

## The number question decides more than the plan

CloseBot does not provision phone numbers and does not reconnect channels itself. It piggybacks on the channels your CRM already holds. On HubSpot, that means the SMS leg inherits HubSpot's own requirements: a registered number, the $75 per month Marketing SMS Add-On, and recipients on US numbers that start with +1 and run 11 digits.

For a US team already paying for HubSpot's SMS add-on, that's convenient. For a team selling into the UK, Germany, Australia, or Canada, it's the binding constraint, and no CloseBot plan fixes it. Your options in that case are the non-SMS channels CloseBot already supports (email, web chat, Messenger, Instagram, WhatsApp) or a separate SMS provider that holds its own numbers in your markets. Confirm how your HubSpot portal is provisioned before you assume the SMS leg will work, because the agent is only as good as the channel underneath it.

## What the stack actually costs per month

The $75 add-on buys you the channel, not the conversation. Here's the full set of line items to model:

| Cost line | What it is |
| --- | --- |
| HubSpot Marketing SMS Add-On | $75 per month per the HubSpot catalog; billing terms and any included message volume aren't specified on that listing |
| CloseBot plan fee | $0 on Free; Business and Agency fees shown in-app |
| Message usage | Free: 100 included, then $0.08 each. Business: included up to your limit, wallet overage past it. Agency: per-message rate billed to you, re-billed to clients |
| Agent Node "unlimited potential" | Once you unlock it to add many tools or long instructions, billing switches from segments to token costs, which can mean more billed units per message |
| Knowledge library storage | Charged on the text size of uploads, not the file size; 1MB of text is roughly 1,000 pages |
| AI provider tokens | CloseBot's V2 documentation says you supply your own OpenAI or Anthropic API key and cover those costs; the plans page says CloseBot does not allow bring-your-own-key for security reasons |

That last row is a genuine discrepancy between two CloseBot properties, and it matters: if you pay the model provider directly, your real cost per conversation depends on prompt size and tool count. Ask support to confirm which model applies to a new account before you build a cost model around it.

👉 [Check the plan fees in the subscription screen before you commit](https://closebot.com/plans?fpr=li87)

## Four other HubSpot SMS apps, on the points that matter

None of these publish prices on the pages reviewed, so this comparison sticks to capability and constraints.

| App | Two-way SMS | AI | Verified constraint |
| --- | --- | --- | --- |
| **Salesmsg** | Yes, from contact, deal and ticket records, with a shared inbox per location | AI agents reply in seconds, qualify over text, book into HubSpot Meetings and hand off to the contact owner | Every user needs a Salesmsg account; opt-out syncs to the HubSpot contact property; vendor cites a 4.5 Marketplace rating and SOC 2 Type II, HIPAA and TCPA claims |
| **YetiConnect** | Yes, on every Sales Hub tier including Free and Starter | AI Smart Dialer, plus AI-drafted follow-ups from contact context | Sequence SMS steps and workflow SMS triggers require Sales Hub Professional or Enterprise; setup quoted at under 15 minutes with 10DLC built in |
| **Bland** | Yes, but only on Enterprise plans | Voice and SMS AI agents that create and update CRM records mid-conversation | SMS needs number setup and A2P registration in the United States; plans are Enterprise (custom), Start (usage-based, no monthly fee) and Build |
| **Sinch Engage** | Yes, plus MMS, WhatsApp and RCS | Send SMS action inside HubSpot's Breeze Agent Builder, reading CRM context and checking opt-out before sending, with human approval | Trial includes 25 free credits; a November 2026 reviewer flagged API limits on customisation inside HubSpot, and Sinch says it is working with HubSpot on the issue |

The pattern across that table is where AI and two-way messaging sit in the pricing stack. Bland puts SMS behind its Enterprise tier and a US A2P registration. YetiConnect gives two-way SMS away on Free and Starter but holds sequence steps and workflow triggers for Sales Hub Professional and up. Sinch bundles a small trial and leans on HubSpot's own agent framework. CloseBot's split is different again: the agent capabilities are the product at every tier, and the variable is message volume, user seats and white-label billing.

Sinch's marketplace pricing block was last updated on October 8, 2026, and Bland's on October 16, 2026. Both carry the standard HubSpot disclaimer that the figures are display-only. Re-check before you order.

## Questions that come up before buying

**Can I keep my existing business number?**
That depends on the channel, not on CloseBot. CloseBot doesn't own numbers; it works through whatever SMS channel your CRM holds. On HubSpot that means a number registered in HubSpot and approved for marketing use. If your number already lives in HubSpot, the agent inherits it.

**We're not a US company. Does any of this work?**
The SMS leg is gated by HubSpot's requirement for a US number starting with +1 and 11 digits. CloseBot itself runs on email, web chat, Messenger, Instagram and WhatsApp through the same CRM connection, so those channels remain available. For SMS outside the US you'd need a provider that issues local numbers in your markets.

**Will the AI send something it shouldn't?**
Your controls are per-agent tool toggles, confidence thresholds and attempt caps on objectives, and follow-up windows that respect the source's quiet periods. A third-party review rates the oversight features as partial, so if you need mandatory human approval on every message, look at how Sinch handles it in HubSpot's Agent Builder and compare.

**Does CloseBot sync opt-outs back to HubSpot?**
CloseBot's materials don't document opt-out handling in the pages reviewed. HubSpot's own SMS rules require opt-out language in every message, and Salesmsg and Sinch both claim opt-out syncing to the contact property. Ask CloseBot support directly if this is a compliance requirement for you.

## Which plan fits which situation

Solo operator or a single agent handling one lead source: **Free**. 100 messages a month, $0.08 after that, no commitment, and enough to see whether the agent books anything real.

One business with a working agent and steady volume: **Business**. Messages are included up to your limit, and the wallet overage stops a busy month from turning into a surprise invoice.

Agency selling agents to clients: **Agency**, on the 7-day trial. The white-label and re-billing views are the reason to be on it, and the $5 per additional user is the cost of adding seats. Confirm the per-message rate you'll be billed at before you set client pricing, because CloseBot's own pages quote two different numbers.

Before you pay, confirm two things: whether your HubSpot portal has an SMS number approved for marketing (without it, the SMS half of the agent has nothing to run on), and which AI provider arrangement applies to your account, since that determines your real cost per conversation.

👉 [Open CloseBot's plans page and start on the free tier](https://closebot.com/plans?fpr=li87)
