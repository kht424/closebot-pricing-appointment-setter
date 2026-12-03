# Conversational AI Appointment Setter: What It Books, What It Costs, and Which CloseBot Plan Fits (Full Plan and Pricing Breakdown)

A conversational AI appointment setter runs the whole booking conversation: it picks up the incoming call, text or chat, works out whether the person wants to book, reschedule or cancel, checks live availability, collects the details your team needs, sends the confirmation, and passes the thread to a human when the request falls outside its rules. A booking widget waits for someone to choose a slot. This thing keeps working when the customer changes their mind halfway through.

CloseBot is the messaging-first version of that. It books through chat and SMS inside HubSpot and HighLevel, and it charges by message instead of by seat: a free plan capped at 100 messages a month, a Business plan that starts at 500, and an Agency plan at a flat $0.012 per message that resellers bill onward at their own markup. That shape fits lead flows that arrive as texts and DMs. It will not answer your phone.

> **Quick verdict.** Start on the free plan. 100 messages costs nothing and tells you whether the flow builder matches how your team qualifies leads. Past that ceiling, choose a Business plan whose message cap sits above your real monthly volume, because overage is billed at double the in-plan rate. Agencies reselling appointment setting should price the $0.012/message Agency plan against their client list.
>
> 👉 [See CloseBot's plans and current message pricing](https://closebot.com/plans?fpr=li87)

## All three CloseBot plans side by side

| Plan | Who it's for | Messages included | Price and billing | Sign up |
| --- | --- | --- | --- | --- |
| Free | One-person businesses, and anyone testing the builder before committing | 100/month, then $0.08 per extra message | $0, no card required, monthly | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Teams booking from their own pipeline | 500/month on any paid tier; the ceiling can be raised | Monthly fee set by the ceiling you choose; overage at 2× the in-plan per-message rate, drawn from your wallet | [Open the Business plan signup](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| Agency | Agencies building done-for-you agents to resell | Metered, no ceiling | $0.012 per message flat, re-billed to clients at your markup, wallet-funded | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things about that table need spelling out. CloseBot prices Business plans by the message ceiling you select, so the monthly fee rises with volume instead of sitting at one published list price; check the current figure on the plans page before you budget. And the free tier withholds some of the more advanced job flow actions, which is exactly the part you need once qualification branches by service type or location.

## What a conversational AI appointment setter does in five steps

The workflow is consistent across vendors, and it explains why these systems handle requests that a calendar link cannot:

1. **Answer the request immediately.** Phone, SMS or web chat, whichever channel the customer used.
2. **Read the intent.** New booking, reschedule, cancellation, or a question that has nothing to do with scheduling. Natural language, not a numbered menu.
3. **Pull live availability** and offer real slots, then confirm one.
4. **Collect what the appointment requires.** Contact details, reason for the visit, preferred provider or location.
5. **Confirm and hand off.** Send the confirmation automatically, or escalate to a person with the full conversation attached.

Step 2 is where the money is. A lead who asks "is the inspection actually free?" before booking, or who wants Wednesday instead of Tuesday, or who mentions a second property halfway through, breaks a form. A conversational agent absorbs that and keeps going.

## How CloseBot handles the booking

CloseBot's build surface is a visual flow builder. You wire the conversation as nodes, and a debugging panel lets you run the flow before it touches a live lead. Reviewers on G2 single out the granular control this gives them, along with the ability to run one bot across multiple subaccounts rather than deploying a copy per client.

The newer Agent Node collapses that granularity: instead of a node for each conversational step, you get a single AI node that reasons through the exchange. It is also the feature that changes how you get billed, which the next section covers.

Native integrations are HubSpot and HighLevel. Booking, record updates and conversation history live inside those platforms, which is the main reason agencies working in HighLevel gravitate to CloseBot in the first place. If your stack is Salesforce, Zoho or a standalone calendar, budget for integration work through a connector layer before you assume the booking will land in the right place.

Whether reschedules, cancellations and human handoffs behave the way you want depends on the flow you build. Test all three on the free plan before you port a real calendar across.

## The message meter is the real price

Every reply the agent sends counts. CloseBot's own explanation is that one message equals one segment, unless you use the Agent Node with tools and unlimited instruction size unlocked, in which case you are billed token costs and a single reply can consume several segments. A conversation that runs six turns uses six messages, so a 500-message ceiling is roughly eighty short conversations, not five hundred.

Run the arithmetic on a month of 1,000 bot messages:

- **Free plan:** 100 included, 900 at $0.08 = **$72** in message fees, on top of nothing else.
- **Agency plan:** 1,000 × $0.012 = **$12**.
- **Business plan:** 500 included, the other 500 at double the in-plan rate drawn from your wallet, plus the monthly ceiling fee. You need that fee to finish the sum, which is why the ceiling you pick matters more than the headline number.

Storage is metered separately. The knowledge library bills on the text size of what you upload, and 1MB of text is roughly 1,000 pages, so a handful of service PDFs and a crawled site is not a rounding error at scale.

Then there is the question of whose AI bill you are paying. CloseBot's plans page states it does not allow bring-your-own-key, citing security. An earlier help-centre article describes CloseBot V2 as requiring your own OpenAI or Anthropic API keys, with token costs billed to you directly. Both statements cannot be current, and the gap is real money once you pass a few thousand messages. Ask support which applies to your account before you model year-one cost.

## The trial, the refund policy, and what to confirm before paying

Paid plans come with a 7-day trial before the first charge, and CloseBot states plainly that there are no refunds. The trial is your entire safety net, so use it on real traffic rather than a demo calendar.

Two questions worth sending to support in the same email: whether token costs sit inside the subscription or on your own provider account, and which security certifications CloseBot can document. The plans page claims the "highest levels of security compliance" without naming a single certification, so if you are handling patient intake or financial data, ask for the SOC 2 report and a signed BAA rather than accepting the sentence.

👉 [Start the 7-day paid-plan trial and test your own flow](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## What buyers actually report

The public review base is thin, which is itself information. Trustpilot shows a handful of entries: praise for doing things HighLevel's built-in AI does not, and complaints about complexity, features that keep changing, and support responsiveness on a data-history issue.

G2 reviewers are more specific and more positive. Recurring points are the flow builder's control, the debugging panel, one bot serving multiple subaccounts, after-hours coverage, and the free tier as a low-risk entry. The most useful caveat comes from a reviewer who notes that teams skipping the tutorials and best practices end up with weak bots. That matches the product's shape: CloseBot hands you a builder, not a finished appointment setter, and the quality of the output tracks the effort you put into the flow.

CloseBot's own marketing cites over 1 million booked appointments across industries and 1,000+ agencies on the platform. Those are vendor figures, not audited numbers.

## Compliance and data handling

For messaging flows, the compliance work sits in consent and opt-out handling: where the number came from, whether marketing texts are permitted, and whether "stop" is honored immediately. Build that into the flow rather than bolting it on later.

If you connect CloseBot to an outbound calling stack, a separate rule applies. Voice AI vendors point out that since the FCC's 2024 ruling, an outbound AI call needs the person's prior consent under the TCPA, some states add their own requirements, and inbound calls are unaffected. That rule follows the calls, not the chat, but it catches teams who assume an AI agent sits outside telemarketing law.

One distinction to carry into every vendor conversation: HIPAA "self-attested" is not the same claim as an audited HIPAA program, and several voice AI vendors describe their own posture with exactly that qualifier. Ask what is attested, what is audited, and who did the audit.

## How it compares with the voice-first options

CloseBot competes in a crowded field, and the split that matters is channel.

| Tool | Primary channel | Verified detail |
| --- | --- | --- |
| Retell AI | Voice, plus chat, SMS and web widgets | Pay as you go from $0, $0.07–$0.31 per minute, 60 free minutes, 20 concurrent calls; SOC 2 Type II and HIPAA stated, 99.99% uptime |
| Synthflow | Enterprise voice on its own telephony | SOC 2 Type 2, ISO/IEC 27001, GDPR, HIPAA (self-attested), PCI DSS v4.0.1; positions itself for confirmations, reminders and callbacks rather than cold calls |
| Dialpad | Voice, chat and text on one platform | Shared conversation context across channels, with human handoff carrying the full history |
| Centerfy | SMS, Messenger, Instagram, WhatsApp, live chat, HighLevel | Reminders by SMS, email and voice, plus automated follow-up on no-shows |
| Convoso | Voice and text for outbound sales teams | Compliance tooling, voicemail detection and caller ID reputation management |

Retell is the only one of these with a published per-minute rate: $0.07–$0.31 depending on the model and configuration, with 60 free minutes to start. At 1,000 minutes a month that is $70 to $310, which is a different cost structure from CloseBot's per-message meter and a different job. Voice tools answer the phone. CloseBot answers the text.

## Who should skip CloseBot

- **Phone-first businesses.** Dental practices, home services and clinics where most bookings arrive as calls need a voice agent. CloseBot will not pick up.
- **Anyone who needs a booking link, not a conversation.** If your volume is a handful of appointments a week and nobody asks questions before booking, a calendar link costs less and breaks less.
- **Teams that need named certifications today.** If procurement requires a SOC 2 report or a signed BAA before pilot, confirm those exist before you build a flow you cannot deploy.
- **Salesforce or custom-CRM shops.** Native integrations are HubSpot and HighLevel. Everything else is connector work.

## FAQ

**How much does a conversational AI appointment setter cost?**
CloseBot starts at $0 for 100 messages a month, then $0.08 per message over that on the free tier. Business plans are priced by message ceiling, starting at 500 messages with overage at double the in-plan rate. The Agency plan is $0.012 per message flat. Voice-first alternatives bill per minute instead; Retell publishes $0.07–$0.31 per minute.

**Is there a free plan or a trial?**
Both. The free plan is permanent and capped at 100 messages a month. Every paid plan also includes a 7-day trial before you are billed.

**Can I get a refund if it doesn't work out?**
No. CloseBot states there are no refunds, which makes the 7-day trial the only exit window.

**Can it reschedule and cancel, or only book?**
The builder supports the logic; whether your agent handles changes cleanly depends on the flow you build. Test a reschedule and a cancellation on the free plan before going live.

**Does it work with my CRM?**
Natively with HubSpot and HighLevel, including record updates and calendar booking. Other CRMs need a connector.

**Is outbound AI appointment setting legal?**
Inbound conversations are not affected by the FCC's 2024 ruling on AI voice calls. Outbound AI calls require prior consent under the TCPA, and some states add rules on top. Consent and opt-out handling belong in your flow design, whichever channel you use.

## How to decide

Match the plan to your message volume and your business model, not to the feature list:

- **Testing whether chat booking works for you** → free plan, 100 messages, no card.
- **Booking from HubSpot or HighLevel at real volume** → Business plan with a ceiling above your busiest month, since overage costs double.
- **Selling appointment setting as a service** → Agency plan at $0.012 per message, marked up to your clients.
- **Needing the phone answered** → a voice-first tool, not this one.

Before you enter a card, get two answers in writing: whether AI token costs are inside the subscription or billed to your own provider account, and which certifications CloseBot can actually produce. Those two answers decide whether the first year costs what you think it does.

👉 [Check CloseBot's current plans, message rates and trial terms](https://closebot.com/plans?fpr=li87)
