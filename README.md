# ElevenLabs plans: which tier do you actually need, what does a finished minute cost, and what will you really pay? (All seven tiers compared, plus the credit rules that decide your bill)

ElevenLabs plans run from $0 to $990 a month: Free, Starter at $6, Creator at $22, Pro at $99, Scale at $299, Business at $990, and Enterprise on request. Most individual creators end up on Starter ($6) or Creator ($22). What separates those two is usually not volume but whether you need a Professional Voice Clone and a commercial license.

Two things decide whether a plan was worth the money, and neither is obvious from the pricing page. First, a finished minute of audio costs two to three times a generated minute, because retakes are billed. Second, several rules about rollover, downgrades and top-ups live only in the FAQ. Below is every tier, what a credit actually buys, the point where Creator stops being cheaper than Pro, and the restrictions to check before you enter a card.

> **Quick pick**
> - Testing voices, nothing published yet: **Free ($0)**
> - First monetized channel, around 30 minutes of audio a month: **Starter ($6/mo, $5/mo annual)**
> - You want your own cloned voice, or you need 90,000+ credits: **Creator ($22/mo, $18.33/mo annual)**
> - More than about 550 generated minutes a month: **Pro ($99/mo)**
> - 3 people sharing a workspace: **Scale ($299/mo)**. 10 people: **Business ($990/mo)**
>
> 👉 [See all seven plans and current prices](https://try.elevenlabs.io/trytts)

## All ElevenLabs plans side by side

Prices are USD and exclude taxes, which are added at checkout. Annual billing gives two months free on every paid tier, and the annual total is exactly ten times the monthly price, so there is no first-year discount that quietly disappears at renewal.

| Plan | Price (monthly / annual per month) | Credits per month | What you get | Best for | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 10,000 (~10 min) | Text to Speech, Speech to Text, Sound Effects, Voice Design, Music, Productions, Image; Studio with 3 projects; 3 images a day; no commercial license; no rollover | Hearing the voices before paying | [Start free](https://try.elevenlabs.io/trytts) |
| Starter | $6 / $5 ($60 a year) | 30,000 (~30 min) | Commercial license, Instant Voice Cloning; first month $1 | A first monetized channel | [Open Starter](https://try.elevenlabs.io/trytts) |
| Creator | $22 / $18.33 ($220 a year) | 121,000 (~121 min) | Everything in Starter plus 1 Professional Voice Clone and the option to buy extra credits; first month $11 | Creators who need their own voice | [Open Creator](https://try.elevenlabs.io/trytts) |
| Pro | $99 / $82.50 ($990 a year) | 600,000 (~600 min) | Higher volume; Image & Video through the API | Long-form narration and heavy monthly output | [Open Pro](https://try.elevenlabs.io/trytts) |
| Scale | $299 / $249.17 ($2,990 a year) | 1,800,000 (~1,800 min) | 3 workspace seats, team collaboration, 3 Professional Voice Clones | A team of up to 3 | [Open Scale](https://try.elevenlabs.io/trytts) |
| Business | $990 / $825 ($9,900 a year) | 6,000,000 (~6,000 min) | 10 seats, 10 Professional Voice Clones, low-latency TTS "as low as 5c/minute" | A team of up to 10 | [Open Business](https://try.elevenlabs.io/trytts) |
| Enterprise | Custom | Custom | DPA and SLAs, HIPAA BAAs, custom SSO, more seats and voices, higher concurrency, fully managed Productions dubbing, volume discounts, priority support | Compliance requirements and large scale | [Ask for an Enterprise quote](https://try.elevenlabs.io/trytts) |

Seats follow a fixed rule: Free through Pro include 1 Full seat, Scale includes 3, Business includes 10, and every plan adds 20 Basic seats on top. If you need an 11th full seat on Business, the pricing page points you to Enterprise rather than selling an add-on.

Payment is by credit card, Apple Pay or Google Pay. Customers in India can pay with UPI and are billed in INR; everyone else pays in USD. Prepaid cards are not accepted directly.

## What a credit buys

Every product draws from the same pool, so a dubbing job and a voiceover compete for the same 121,000 credits on Creator. These are the official rates:

| Task | Credits | What it means in practice |
| --- | --- | --- |
| Text to Speech (web app) | 1 per character | ~1,000 characters ≈ 1 minute of speech |
| Speech to Text | 330 per minute | 1 hour of audio = 19,800 credits |
| Eleven Music | ~900 per minute | Exact cost varies by plan and is shown before you generate |
| Sound Effects | 200 per generation, or 40 per second with manual duration | Cheaper per second when you set the length yourself |
| Voice Changer / Voice Isolator | 1,000 per minute | One clean-up pass on a 5-minute clip is 5,000 credits |
| Dubbing | 2,000 to 13,500 per minute | 2,000 with a watermark or 3,000 without in the app; 5,000 or 10,000 in ElevenCreative; 13,500 on Dubbing v2 |

Those last two rows are where budgets break. A single hour of transcription eats 19,800 credits, which leaves a Starter account with 10,200, roughly ten minutes of speech. One minute of watermark-free dubbing in Dubbing Studio costs 10,000 credits, the entire Free monthly allowance, and Dubbing v2 at 13,500 is about 11% of Creator's month for 60 seconds of output.

Image and Video are available from Starter and come out of the same pool, with the cost shown before you generate. On Free you get images only, three a day. Using Image & Video through the API requires Pro or higher.

## A finished minute costs more than the plan page says

Divide the plan price by its minutes and you get somewhere between $0.17 and $0.20 per generated minute: $0.20 on Starter, $0.18 on Creator, about $0.165 on Pro, Scale and Business. That number is real, but it describes a perfect take.

Credits are charged per generation, not per download. If you generate a line, dislike the pacing, and generate it again, you pay twice. The web app gives you 2 free regenerations within 2 hours, but only when the text, the voice and the model all stay identical. Change one word, fix the pronunciation of a name, or add a pause, and the next take is billed in full. That does not apply to the API or to Enterprise workspaces.

Budget two or three takes per finished minute and the effective cost becomes $0.36 to $0.54. This is the single biggest reason people run out of credits mid-month on a plan that looked generous.

## Where Creator stops being the cheap option

Extra credits are sold at roughly the same per-minute rate as the plan itself: about $0.20 on Starter, $0.18 on Creator, $0.17 from Pro up. Upgrading therefore saves you at most three cents a minute. You move up for the voice clone, the seats or the volume, not for a discount.

That makes the Creator versus Pro comparison straightforward. Creator plus extra minutes reaches Pro's $99 at about 549 generated minutes: $22 + 428 × $0.18 = $99. Below roughly 550 minutes a month, Creator with top-ups costs less. Above it, Pro is cheaper and comes with 600,000 credits included.

For most solo creators, 550 minutes is audiobook territory. A weekly eight-minute YouTube video with three takes per segment lands at about 104,000 credits a month, comfortably inside Creator with around 17,000 to spare.

👉 [Start on Creator if you need a cloned voice or 120,000+ credits](https://try.elevenlabs.io/trytts)

## The rules that only appear in the FAQ

These decide whether an upgrade or downgrade works out, and none of them are on the plan cards.

**Rollover.** Credits reset each billing cycle, counted from the day you subscribed. On paid plans, unused credits roll over for up to two months, capped at 2x your monthly quota, with the balance capped at 3x. Rollover does not apply to Free.

**Downgrades wipe the rollover.** Rollover ends the moment you downgrade or cancel. Your current plan runs to the end of the cycle, then the workspace drops to Free and any leftover paid credits are lost. Export what you need before that date.

**Upgrades restart the clock.** Moving to a higher plan restarts your billing cycle immediately, and unused credits carry into the new allowance. Upgrading mid-month is not penalized, but it does reset your renewal date.

**Top-ups are separate.** Pay-as-you-go credits sit outside your plan allowance and expire 12 months after purchase.

**Single generations have a ceiling.** In the web app, one generation can run to 10,000 characters on Eleven v4 and 5,000 on other models. Longer scripts have to be split.

**Model choice changes API consumption.** In the web app every model costs 1 credit per character. Through the API, Eleven v4, v3 and Multilingual v2 cost 1 credit, while Turbo, Flash and v3 Conversational cost 0.5, so the same credits buy twice the characters on the faster models.

**Commercial rights start at Starter.** Free output cannot be used commercially, and audio generated on Free stays non-commercial even if you upgrade later. If the voiceover is going into a monetized video, a product or an ad, you need a paid plan from the first generation.

👉 [Compare the plan that matches your monthly credit burn](https://try.elevenlabs.io/trytts)

## Which plan fits your workload

The credit math is easier to apply to a specific schedule than to an abstract minute count. These estimates assume three takes per finished piece and 4.33 weeks a month.

- **One Short a week, around 1,000 characters:** about 13,000 credits. Starter covers it. Free does not, and Free also lacks the commercial license.
- **One Short a day:** about 90,000 credits, past Starter's 30,000. Creator.
- **One eight-minute YouTube video a week:** about 104,000 credits. Creator, with roughly 17,000 left over.
- **Anything in your own cloned voice:** Creator at minimum, because Professional Voice Cloning starts there. Starter only includes Instant Voice Cloning, built from a short sample.
- **Non-English dubbing at volume:** check the per-minute rates first. One minute of Dubbing v2 costs 13,500 credits, so an hour of source audio in three languages is far beyond Creator.
- **Three people in one workspace:** Scale, which also includes 3 Professional Voice Clones.
- **Ten seats, compliance paperwork or SSO:** Business or Enterprise.

A useful sanity check: add up the credit cost of everything you plan to make in a month, not just the voiceover. Transcription, sound effects and dubbing all draw from the same balance.

## API pricing is a separate bill

The subscription covers credits inside the app and through the API, but the API also has published per-unit rates that matter if you are building a product rather than making content. Text to Speech costs $0.08 per 1,000 characters on Eleven v4, v3 and Multilingual v2, and $0.04 per 1,000 characters on v4 Turbo, v3 Conversational, Flash and Turbo. Music is $0.15 a minute, Sound Effects and Voice Changer or Voice Isolator are $0.12 a minute, Dubbing v1 is $0.33 a minute, and Dubbing v2 is $2.20 a minute.

Two practical notes for developers. Flash and Turbo consume 0.5 credits per character through the API, so a plan's allowance stretches twice as far on those models. And Image & Video through the API requires Pro or higher, whatever your credit balance looks like.

## FAQ

**Can I use the Free plan commercially?**
No. The commercial license starts at Starter ($6/mo). Audio generated on Free cannot be used commercially, and upgrading later does not retroactively license it.

**Do credits expire?**
They reset each cycle. Paid plans roll unused credits over for up to two months, capped at 2x your quota with a 3x balance ceiling. Top-ups expire after 12 months. Rollover disappears if you downgrade or cancel.

**How much does annual billing actually save?**
Two months. Starter is $60 a year instead of $72, Creator $220 instead of $264, Pro $990 instead of $1,188, Scale $2,990 instead of $3,588, Business $9,900 instead of $11,880. Renewal is the same price, so the saving repeats every year.

**What do the $1 and $11 first-month offers work out to?**
Starter's first year on monthly billing is $1 + $6 × 11 = $67, against $72 normally. Creator is $11 + $22 × 11 = $253, against $264. Each offer can be used once per account, and annual billing is still cheaper over 12 months.

**Can I cancel whenever I want?**
Yes. Cancellation takes effect at the end of the current cycle, and the workspace then drops to Free with any remaining paid credits forfeited. If you want money back rather than a cancellation, contact support before using any credits, since the refund window closes once credits are spent.

## Before you enter a card

Match the plan to the work, not to the biggest number on the page. Testing voices costs nothing. A first monetized channel needs Starter at $6. A cloned voice or a daily publishing schedule needs Creator at $22. Past roughly 550 generated minutes a month, Pro is cheaper than Creator plus top-ups. Seats start at Scale, and anything involving HIPAA, custom SSO or volume terms goes to Enterprise.

Two things to confirm at checkout: prices exclude taxes, which are added at the point of payment, and prepaid cards are not accepted. And if you plan to downgrade later, spend or export your rolled-over credits first, because they do not survive the change.

👉 [Pick your ElevenLabs plan and start with the first-month offer](https://try.elevenlabs.io/trytts)
