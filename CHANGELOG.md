# Changelog

## Factor set v0.3-f2, 22 December 2026

Claude Opus 5.6 and Claude Sonnet 5.6 are priced, at Anthropic's list prices. Opus 5.6 costs 4 USD per million fresh input tokens, 5 and 8 for the five-minute and one-hour cache write, 0.20 for a cache read and 20 for output, the same as Opus 5.5. Sonnet 5.6 costs 2, 2.50, 4, 0.10 and 10, the same as Sonnet 5.5. Both read their cache at 0.05 of fresh input, and neither has a long-context price.

Anthropic lists a fast-mode price for Opus 5.6, 2 times standard, for Claude on Google Cloud (Anthropic managed). The set carries the same multiplier, so a fast request is priced rather than refused. Sonnet 5.6 has no fast mode.

No other value changed: anything computed under v0.3-f1 comes out the same under v0.3-f2.

## Methodology 0.3, factor set v0.3-f1, 1 December 2026

Published after an adversarial review of the first public draft, which found that the method trusted list prices only where they lowered the result, had no term for long contexts, and described two of its calibration figures wrongly.

- One price rule, both ways: where nothing is measured, a token kind's energy against fresh input is the model's own price ratio. Cache writes now count at 1.25 (five minutes) and 2 (one hour), fast mode at 2 on energy and price. Prices are never compared across models.
- A long-context term: the attention pairs of each request, 1.15 Wh per billion for a mid-size model, fitted to Epoch AI's estimate for 100,000 tokens in.
- On-site water per kWh of IT energy, as WUE is defined, and water ranges in the band.
- An embodied hardware proxy, 0.042 kg CO2e per kWh from Google's figures, reported apart.
- Region values refreshed: EPA eGRID2023 rev2 (0.35 kg CO2e per kWh, range 0.11 to 0.64), AWS 2025 PUE 1.14, LBNL 2024 water.
- The calibration table says which figures are estimates, which token counts are assumed, and that the Google benchmark figure covers highly utilised machines in the most efficient data centres.
- A sensitivity table for the weakest assumptions, a recomputation rule, test vectors, and a status section.

The worked example goes from 23.3 Wh under v0.2-f3 to 56.6 Wh, more than half of it the new long-context term.

## Factor set v0.2-f3, 1 December 2026

The cache-read share became each model's own price ratio instead of 0.1 for every model, and Fable and Mythos 5.2 were priced. The prices themselves had not changed: v0.2-f1 already put Opus 5.5 at 0.05 and Fable 5.1 at 0.025. The flat 0.1 came from the internal methodology 0.2 and went unexamined until the first month's report, computed under v0.2-f2, showed cache reads carrying most of the energy; this set was made the same day. Superseded the same day by v0.3-f1.

## Factor set v0.2-f2, 25 November 2026

A cache write has two list prices: five minutes at 1.25 times fresh input and one hour at 2 times. The telemetry says which one a write was, and the one-hour write is now priced at its own rate. This changes the list cost only; energy is unchanged.

## Factor set v0.2-f1, 30 October 2026

The first factor set: methodology 0.2 applied to Claude models, with the assumed region `anthropic-global`, Anthropic list prices as of 30 October 2026 and the uncertainty band.

## Methodology 0.1 and 0.2, September 2026

Internal versions, not published: the calculation chain, the two per-token values and their calibration (0.1); region as an input to PUE, grid intensity and water, the carbon views and the rules for claims (0.2).
