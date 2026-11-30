# VoiceCost #3: Prices held steady. Our example call is still $0.0916/min

<!--
SUBJECT LINE OPTIONS
1. Prices held steady. Our example call is still $0.0916/min
2. A quiet week: one 2.6% bump at Cartesia, and your call cost didn't move
3. Switching your phone carrier saves more than any price change this week

PREVIEW TEXT OPTIONS
1. One small Cartesia change, euro drift at Gladia, and a telephony tip worth $0.0025 a minute.
2. Deepgram's Nova-3 promo is still running at $0.0048. Here's what a real call costs today.

All figures: VoiceCost daily snapshots 2026-11-22 to 2026-11-29 (data/snapshots, data/changes), read from each vendor's public pricing page.
-->

Hi, it's John with this week's VoiceCost update.

**Short version: prices held steady.** VoiceCost checked every tracked vendor's pricing page each day from November 22 to November 29. One list price moved, by a cent an hour. Everything else was flat or exchange-rate drift. No vendors or plans were added or removed, so we still track 24 vendors and 66 price lines. A quiet week is a real result: the stack you priced last week costs the same today.

## What moved

- **[Cartesia](https://voicecost.net/vendors/cartesia.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003) Ink speech-to-text (Scale plan): $0.39 → $0.40/hr.** That's $0.0065 → $0.0067 a minute, up 2.6%, on November 28. Cartesia's page lists Ink at 3 credits per second of audio, or $0.40 per hour on the Scale plan.
- **Exchange-rate drift:** [Gladia](https://voicecost.net/vendors/gladia.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003) charges in euros (€0.68/hr real-time, €0.16/hr Solaria-3 async, both unchanged). In dollars, real-time moved from $0.012455/min on Nov 22 to $0.012418, and Solaria-3 async from $0.002931 to $0.002922, well under 1%.

Every daily entry is in the [changes log](https://voicecost.net/changes.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003).

## Our example call: still $0.0916 a minute

Same example stack as always (an inbound call where the agent talks 50% of the time at about 800 characters per spoken minute), on the Nov 29 snapshot:

| Piece | Choice | $/min |
|---|---|---|
| Platform | [Vapi](https://vapi.ai/?aff=johnwg) hosting | $0.0500 |
| Speech-to-text | Deepgram Nova-3 streaming (current price) | $0.0048 |
| LLM | GPT 4.1 mini (Retell's published per-minute rate) | $0.0128 |
| Text-to-speech | [ElevenLabs](https://try.elevenlabs.io/zwx7c5awvwsw) Flash / Turbo, $40/1M chars × 400 chars/min | $0.0160 |
| Telephony | Twilio inbound (rate listed by Vapi) | $0.0080 |
| **Total** | | **$0.0916** |

No change from last week. A 5-minute call is about **$0.46**.

One thing to watch: [Deepgram](https://voicecost.net/vendors/deepgram.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003)'s page still shows Nova-3 at a promotional $0.0048/min next to a struck-through $0.0077 list price. If that promo ends, this same call goes back to $0.0945 a minute.

## This week's tip: check your phone line

With prices flat, the easiest saving is the line people rarely look at: telephony. Vapi lists three rates, and swapping only that line in the stack above gives:

- **Telnyx ($0.0055/min):** $0.0891/min, or about $0.45 for a 5-minute call.
- **Twilio inbound ($0.008/min, our example):** $0.0916/min, or about $0.46.
- **Twilio outbound ($0.014/min):** $0.0976/min, or about $0.49.

Inbound to outbound on Twilio is a $0.006 swing a minute, bigger than this week's Cartesia change. If you run outbound campaigns, price the outbound rate, not the inbound one. Try your own mix in the [calculator](https://voicecost.net/voice-agent-cost-calculator.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003), or compare platforms with [Vapi vs Retell](https://voicecost.net/compare/vapi-vs-retell.html?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003). We never guess: a price shows only when the vendor publishes it.

## Tell me what to track

[Open VoiceCost](https://voicecost.net/?utm_source=newsletter&utm_medium=email&utm_campaign=issue-003) and try your own numbers. **Hit reply** and tell me which vendor, model or comparison you want added. Every reply gets read.

Got this from a friend? [Get the weekly voice AI price changes. Free.](https://voicecost.beehiiv.com/subscribe)

**Pricing this out for your business?** Get a free AI Opportunity Assessment from Points Beyond. We build voice agents and automation for small and medium-sized businesses. [Get a free AI Opportunity Assessment](https://pointsbeyond.ai/contact/?utm_source=voicecost&utm_medium=referral&utm_campaign=newsletter-003)

John Whitlock, VoiceCost · Built by [Points Beyond](https://pointsbeyond.ai/?utm_source=voicecost&utm_medium=referral&utm_campaign=newsletter-003)

*Disclosure: the ElevenLabs and Vapi links are affiliate links, and I may earn a commission at no cost to you. My company, Points Beyond, sells voice agent setup services. VoiceCost comparisons use only published vendor prices, and neither influences the numbers.*
