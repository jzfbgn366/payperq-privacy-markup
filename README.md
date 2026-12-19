# PayPerQ review: is it really no-KYC? Real prices, the 5.5% markup, and where privacy actually stops

PayPerQ (PPQ.AI) is a pay-per-query AI aggregator: you top up a balance from ten cents and get per-token access to a few hundred text, image, video, and voice models, with no account, no email, and no subscription. After going through its official pricing page, its privacy documentation, and four independent reviews, the short answer is this: the no-KYC part is genuinely real, the pricing is fair but rarely the absolute cheapest, and the main trade-off is an operator with no publicly named company entity or jurisdiction behind it.

> **Quick take:** no subscription tiers exist at all — there is one mode, a top-up balance. Minimum top-up is **$0.10**, the average web-app query costs **1.50¢**, and a typical user spends about **$4/month**. Best fit: paying with Monero or Lightning for mainstream or uncensored models in small amounts. Worst fit: anyone who needs a named legal entity, audits, or support SLAs.
>
> 👉 [Start with a $0.10 top-up — no account, no email](https://ppq.ai/invite/febae3ed)

## How PayPerQ charges: one balance, no plans

PayPerQ has no plans to compare, because it sells exactly one thing: a prepaid USD balance. You fund it, every query deducts the actual token or per-generation cost, and the balance sits there until you spend it. It doesn't expire, and there's no minimum monthly spend, so an occasional user who chats three times a month pays for exactly three chats.

There's no password reset either. Your credential is a **credit ID** generated in your browser and kept in browser storage/history. Lose it and you're in self-service recovery territory: one documented user case (reported on the NoKYC Directory review) had a credit ID wiped, got it back using the payment record, but found the chat-widget support slow in the meantime. Save the ID somewhere durable the moment you top up.

| Item | Detail |
| --- | --- |
| Plans | Pay per use only — a single top-up balance, no tiers |
| Minimum top-up | **$0.10** |
| Balance currency | USD (crypto is converted at the moment of payment) |
| Balance expiry | None; no minimum spend |
| Average web-app query | 1.50¢ (official figure) |
| Typical monthly spend | $4.00 (official figure) |
| Payment options | Monero, Bitcoin, Lightning (the FAQ says they run their own node), credit card; one reviewer's October check also lists Litecoin and Liquid; gift cards are sold through Bitrefill and redeemed on-site |

The sub-dollar minimum is the practical standout. Most crypto-accepting AI services won't let you experiment with less than a few dollars; here a dime buys a real test run. If that's the trigger for you, 👉 [top up from $0.10 and see the live per-token prices](https://ppq.ai/invite/febae3ed).

## What the models actually cost

The official pricing page, fetched December 13, 2026, lists **359 text models** plus image, video, and audio models billed per generation or per minute (for example, ElevenLabs text-to-speech from $0.04 per 1K characters via API, Deepgram speech-to-text from $0.0043 per minute). Text models bill per token, input and output separately, and cached input reads cost far less than fresh input.

Each model shows two rate sets depending on mode; the table below uses the lower listed set. Prices are USD.

| Model | Input / 1M tokens | Output / 1M tokens | Cache read / 1M |
| --- | --- | --- | --- |
| Claude Sonnet 5.5 | $2.11 | $10.55 | $0.1055 |
| Claude Haiku 5.5 | $0.1055 | $0.5275 | $0.01055 |
| Gemini 3.8 Flash | $0.79 | $3.96 | $0.0791 |
| GPT-6 Luna Pro | $0.1055 | $0.5275 | $0.01055 |
| GPT-6.1 Terra Pro | $1.055 | $5.275 | $0.05275 |

For heavy chat use, check the "prompts per $1" figure shown on each model row; the site calculates it from a measured median query cost.

### The uncensored catalog

PayPerQ also resells uncensored models, which is a big part of why privacy-focused users land here. ModelRanker's October 11, 2026 check counted **7 of them** (6 fine-tunes, 1 abliterated), with per-token prices ranging from $0.07/$0.42 to $2.64/$5.28 per million tokens:

| Model | Input / 1M | Output / 1M | Notes |
| --- | --- | --- | --- |
| GLM 4.7 Flash Heretic | $0.0739 | $0.422 | Cheapest; only abliterated model; 200K context |
| Gemma 4 Uncensored | $0.1714 | $0.5275 | Largest context here, 256K |
| Venice: Uncensored | $0.211 | $0.9495 | Dolphin-tuned Mistral Small 24B, 128K context |
| Venice Role Play Uncensored | $0.5275 | $2.11 |  |
| Hermes 4 405B, Cydonia, Magnum | listed | listed | Also included in the 7 |

At those rates, 1,000 typical chats cost roughly **$0.28** on GLM 4.7 Flash Heretic, **$0.69** on Venice: Uncensored, and **$2.64** on Hermes 4 405B, per the same check. If uncensored models are your reason for being here, 👉 [fund a small balance and run your first uncensored query without signing up](https://ppq.ai/invite/febae3ed).

## The 5.5% markup, checked line by line

PayPerQ charges about **5.5% over upstream rates**, and ModelRanker verified this model by model rather than taking the company's word. Venice: Uncensored costs $0.211 at PayPerQ against Venice's own $0.20 — exactly 1.055×. The same 1.055× ratio holds for Hermes 4 405B, Cydonia, and Magnum against OpenRouter's listed prices. You can see the pattern in the current catalog too: Claude Sonnet 5.5 at $2.11/$10.55 is 1.055× a $2/$10 upstream rate, and the many prices ending in .055, .1055, or .10551 across the pricing page are the same markup showing through.

Three practical conclusions from that math:

- **Versus OpenRouter:** OpenRouter charges no inference markup but adds a 5–5.5% fee when you buy credits, so total cost lands roughly equal. The real difference is payment: OpenRouter needs an account and standard checkout; PayPerQ takes Monero and Lightning with no signup.
- **Versus Venice directly:** Venice sells its own models about 5% cheaper, discloses its company, and requires an account. If you only use Venice's models and don't mind registering, direct is the better deal.
- **Versus doing nothing:** at 1.5¢ per average query, the markup costs you fractions of a cent per conversation. It only becomes material at high volume.

## Privacy: what's protected, and where it stops

This is the part most reviews gloss over, and it matters for a no-KYC audience. The verifiable pieces are real: every prompt from the web app or API is decrypted only inside an **AWS Nitro Enclave**, the enclave code is open source and reproducibly built, and you can compare its published measurement against the running enclave before sending anything. That makes "we don't read your prompts" something you can actually check, which almost no competitor offers.

The boundary is just as important. The enclave protects your prompts **from PayPerQ itself**. The upstream model host (Anthropic, Google, Venice, whoever runs the weights) still receives your prompt in readable form unless the model is labeled end-to-end encrypted, and none of the 7 uncensored models are. Also note:

- The privacy policy says prompts aren't stored, but it keeps your user agent and per-query token counts tied to a random ID, and IP addresses are visible at the network edge.
- **Zero data retention is automatic on the web app but opt-in per request on the API.** API users who skip this setting are running a weaker privacy mode than the marketing implies.
- The policy doesn't address whether prompts are used for training. That question has no documented answer.

Chats default to local browser storage; passkey-encrypted sync (added May 2026) and TEE models (March 2026) exist for stronger setups, and the Enclave Router shipped in late September 2026.

## Trust: anonymous operator, real user gripes

Here's where the reviews diverge sharply, and the scores only make sense with their sources attached:

- **ModelRanker: 45/100** privacy (joint 10th of 35 providers). Penalized for no named jurisdiction, no training policy, and the enclave not covering upstream hosts; credited for no signup, crypto payments, and the verifiable enclave code.
- **NoKYCScore: 8.3/10 privacy, 5.0/10 safety** (reviewed October 23, 2026). KYC level 0 of 4: ID, account, email, and phone all confirmed unnecessary. Zero recorded incidents. Safety is docked for unconfirmed items like independent audits and no named company.
- **NoKYC Directory: privacy 80, trust 64.** Praises true no-KYC access and XMR/Lightning funding; flags the anonymous operator and sparse third-party review volume.
- **KYCNoThanks: 0/100 privacy, 3/100 trust** — which that reviewer explicitly describes as reflecting extreme caution rather than confirmed wrongdoing.

Underneath the spread sits one fact everyone agrees on: the founder (Matt Ahlborg) is public, the company raised a **$500K round on August 12, 2025**, yet no legal entity or jurisdiction is disclosed. User reviews are thin — aitools.xyz shows **3.00/5 from six reviews**, and user feedback collected in 2025 praised the pricing and image generation while complaining about the interface and confusing pricing display.

One more recent data point: a prolific referrer posted on Nostr in November 2026 that referral credits had changed behavior and that 15 support messages went unanswered over two weeks; the issue was resolved publicly and was partly a misunderstanding on his side. Read it as a realistic sample of the support experience: it works eventually, but the chat widget is not a help desk with SLAs. On trust, this review landed where most careful assessments do: treat it like a prepaid burner card. 👉 [Fund only a few dollars' worth and keep your credit ID backed up](https://ppq.ai/invite/febae3ed).

## When PayPerQ isn't the right pick

Three cases where something else serves better:

- **You want the cheapest uncensored access and don't mind an account.** Venice direct sells its models about 5% cheaper and names its company.
- **You're a heavy API user who wants pass-through pricing and mature documentation.** OpenRouter lists 18 uncensored models, discloses a New York jurisdiction, and scores highest on privacy among these (65/100 per ModelRanker), though it requires an account.
- **You want the biggest no-signup catalog.** NanoGPT lists 137 models with crypto top-ups from $0.10 and no account needed.

## How to decide

The decision rule is short. If you want no account, Monero or Lightning payments, and small, occasional spend on mainstream or uncensored models, PayPerQ fits, and the 5.5% markup costs you almost nothing at your volume. If you need corporate accountability, audits, guaranteed uptime, or a password-reset safety net, pick Venice or OpenRouter instead.

If you go ahead: top up an amount you'd be fine losing, back up the credit ID immediately, and if you use the API, turn on zero data retention per request — it doesn't happen by default. Prices move with the catalog, so confirm the live rate on the pricing page at checkout.

👉 [Try PayPerQ with a small top-up and no account](https://ppq.ai/invite/febae3ed)
