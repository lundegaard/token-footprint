# Token footprint methodology

Methodology 0.3, factor set v0.3-f2, 22 December 2026. A working version: values move as better figures are published, and every change gets a new factor set id (section 10).

This methodology estimates the electricity, greenhouse gas emissions and water behind the use of large language models, from the tokens each request consumed. Lundegaard uses it to report the footprint of its own use of Claude Code and Cowork, Anthropic's coding and knowledge-work agents, month by month. Lundegaard also sells AI footprint and optimisation services and uses this method in them.

No provider publishes the energy of a single request. The figures are therefore an estimate, calibrated on the few published per-prompt figures, with every assumption named so that it can be replaced when a better figure appears.

## Status and use

This is an estimate for internal management, published so that it can be checked and improved. It has not been verified or assured by a third party, and it comes without warranty.

Anyone who reports with it should name the factor set, keep the exclusions in section 1 next to the figure, and not present the result as a measurement. For the organisation that buys the AI service, the figure belongs in Scope 3, category 1 (purchased goods and services) of the GHG Protocol: the electricity is metered by the provider, not by the buyer, so it is not Scope 2. Category 1 asks for the cradle-to-gate emissions of what was bought; this method covers the part that can be estimated from tokens, inference electricity and a proxy for the hardware, and nothing upstream of that.

## 1. Boundary

Counted:

- the inference of every model request, for four kinds of token: fresh input, input written to the prompt cache, input read from the prompt cache, and output;
- the attention work that grows with the length of the context;
- fast mode, where a provider serves a request faster on more hardware;
- the data centre's overhead around the accelerators: host CPU and memory, idle machines, and utilisation below that of a benchmark;
- cooling and power distribution, through the PUE (power usage effectiveness: facility energy over IT energy);
- water, both on site for cooling and off site for generating the electricity;
- the embodied carbon of the hardware, as a proxy shown on its own line.

Not counted:

- training and fine-tuning the models;
- network transfer and the user's own devices;
- the sandboxes and containers that agentic tools run in, which send no telemetry of their own;
- server-side tools such as web search or code execution, beyond the tokens they add to a request;
- transmission and distribution losses, and the upstream emissions of fuels: the grid factor is the generation output rate.

## 2. Data

Claude Code and Cowork emit an OpenTelemetry event for each API request. The method reads the model id, the four token counts, how much of the cache write was kept for one hour rather than five minutes, the speed (fast or normal), a timestamp and the tool's own cost estimate. The event carries no prompt and no response.

Anthropic bills extended thinking as output tokens. The method takes the telemetry's output count to include them; the telemetry documentation does not say so in as many words.

The collector keeps that event and the two usage metrics, tokens and cost, and drops every other record. Before anything is stored, it replaces the user's e-mail and account id with a salted SHA-256 pseudonym and deletes the device, host, path and repository attributes. The rest of the event's attributes are stored as sent, among them the session and organisation ids, the request id, the effort level and the part of the tool that sent the request.

For each request the method computes its attention pairs (section 3), and notes whether it ran in fast mode and whether its prompt crosses a price threshold. These need the single request, which a daily total no longer shows. Events are then deduplicated, because a retry can deliver a batch twice, and summed per UTC day, product, model, pseudonym, speed and price tier.

Usage the telemetry does not see, such as chat in the browser, is not in the estimate. A spend export from the provider's admin console serves as a check on cost and is never added to the telemetry.

## 3. The calculation

For each row:

```
input-equivalent tokens = fresh input
                        + five-minute cache write × w5
                        + one-hour cache write × w1h
                        + cache read × r

attention pairs (per request, summed) = N × C + N² ÷ 2 + O × (C + N) + O² ÷ 2

active Wh = ( input-equivalent ÷ 1,000 × 0.10
            + output ÷ 1,000 × 0.25
            + attention pairs ÷ 1,000,000,000 × 1.15 ) × class factor × fast factor

kWh                 = active Wh × 2.2 × 1.14 ÷ 1,000
kg CO2e             = kWh × 0.35          (location-based)
kg CO2e, embodied   = kWh × 0.042         (a proxy, reported apart)
water, litres       = kWh ÷ 1.14 × 0.36 + kWh × 4.52
list cost, USD      = tokens of each kind ÷ 1,000,000 × list price × fast factor × price tier
```

Here `r`, `w5`, `w1h` and the fast factor are the model's own price ratios (section 5), 2.2 is the provisioning factor and 1.14 the PUE. In the attention pairs, `C` is the request's cached prompt tokens, `N` its fresh and cache-write tokens and `O` its output tokens. Results are reported as a monthly total, per request and per 1,000 requests.

Input and output are kept apart because they are different work. Input is processed in one parallel pass (prefill), while every output token needs a pass of its own (decode). On top of that, every token the model computes attends to every token before it. That cost is small for a short prompt and dominant for a long one: a request that reads 400,000 cached tokens makes each of its new tokens attend to all of them. The attention pairs count that work, and section 6 says how its coefficient was set.

On-site water is divided by the PUE first, because WUE (water usage effectiveness) is defined per kWh of IT energy. Off-site water applies to every kWh drawn from the grid.

The list cost is not part of the footprint. It is a check: the tools report their own cost, and the two should agree.

## 4. Factors

| Factor | Value | Range | Basis |
|---|---|---|---|
| Energy per 1,000 fresh input tokens, mid-size model | 0.10 Wh | energy band | calibrated, section 6 |
| Energy per 1,000 output tokens, mid-size model | 0.25 Wh | energy band | calibrated, section 6 |
| Long-context term, per billion attention pairs, mid-size model | 1.15 Wh | energy band | fitted to Epoch AI's 100,000-token estimate, section 6 |
| Class factor: small, mid, frontier | 0.35, 1, 3 | frontier 2 to 5, section 7 | working assumption, not a published figure |
| Provisioning | 2.2 | energy band | Google's production figure is 2.4 times its benchmark accelerator figure, including a PUE of 1.09; without the PUE, 2.2 |
| PUE | 1.14 | | AWS global fleet, 2025; Google reports 1.09 for 2025, Microsoft 1.17 for FY25 |
| Grid intensity | 0.35 kg CO2e per kWh | 0.11 to 0.64 | US average, EPA eGRID2023 rev2; the range is the cleanest and the dirtiest contiguous US subregion |
| Water on site | 0.36 litres per kWh of IT energy | 0.12 to 1.15 | US data centre average, LBNL 2024; the range runs from AWS 2025 to the figure Google uses in its inference paper |
| Water off site | 4.52 litres per kWh | 3.1 to 4.52 | consumption, data-centre-weighted US grid mix, LBNL 2024; the low end from Li et al. 2023 |
| Embodied hardware | 0.042 kg CO2e per kWh | energy band | Google: 0.010 g CO2e embodied in a 0.24 Wh prompt; Mistral's lifecycle study puts hardware at 11 % of its model's emissions |
| Cache read | the model's price ratio | 0.1 in section 7 | section 5 |
| Cache write | 1.25 for five minutes, 2 for one hour | 1 in section 7 | section 5 |
| Fast mode | the model's price ratio, 2 today | 1 in section 7 | section 5 |

Models are classed by family: Haiku is small, Sonnet is mid, and Opus, Fable and Mythos are frontier. The factor set files call the small and mid classes `flash` and `pro`, after the Gemini tiers the factors were first written for. Nobody publishes the energy of one model against another, so the class factors are an assumption, and the frontier factor of 3 is one of the weakest values in the method. Section 7 shows what 2 or 5 would do.

The provisioning factor covers more than idle machines and host CPU. Google's 0.10 Wh benchmark figure was measured on highly utilised machines in its most efficient data centres, so the step to the 0.24 Wh production figure also carries the lower utilisation of real serving.

## 5. Price as a stand-in for energy

Measurements come first. Where none exists for how much energy one kind of token takes against another of the same model, the provider's own price ratio stands in, both ways: below 1 for a cache read, above 1 for a cache write and for fast mode. Prices are never compared across models, because they reflect market position as much as cost.

- **Cache read.** The model keeps the prompt prefix and reads it instead of computing it again. Its share is the cache-read price over the fresh input price.
- **Cache write.** The prefill happens in full and the prefix is then held in memory. A five-minute write costs 1.25 times fresh input, a one-hour write 2 times, and the energy follows.
- **Fast mode.** The same request served faster on more hardware. Fast mode costs 2 times the standard price on every token kind, and so does its energy.

The one price signal the rule leaves aside is Haiku 5.5's dearer rate for prompts above 100,000 tokens. Long contexts already have a physical term (section 3), so that rate changes the list cost only.

| Models | Fresh input, USD per million tokens | Cache read, USD per million tokens | Cache-read share | Fast mode |
|---|---|---|---|---|
| Fable 5.2, Mythos 5.2 | 8 | 0.20 | 0.025 | 2 |
| Fable 5.1, Mythos 5.1 | 10 | 0.25 | 0.025 | none |
| Fable 5, Mythos 5 | 10 | 1 | 0.1 | none |
| Opus 5.6, Opus 5.5 | 4 | 0.20 | 0.05 | 2 |
| Opus 5 | 5 | 0.50 | 0.1 | 2 |
| Opus 4.5 to 4.8 | 5 | 0.50 | 0.1 | none |
| Sonnet 5.6, Sonnet 5.5 | 2 | 0.10 | 0.05 | none |
| Sonnet 5 | 2 | 0.20 | 0.1 | none |
| Sonnet 4.5, Sonnet 4.6 | 3 | 0.30 | 0.1 | none |
| Haiku 5.5 | 0.10 | 0.01 | 0.1 | none |
| Haiku 4.5 | 1 | 0.10 | 0.1 | none |

Anthropic list prices as of 30 October 2026, with Fable and Mythos 5.2, fast mode and the Haiku 5.5 threshold as of 1 December 2026, and Opus 5.6 and Sonnet 5.6 as of 22 December 2026. Every model has the same cache-write ratios, 1.25 and 2. A model that is not in the table stops the computation until it has been priced and a new factor set issued.

The measured anchors (section 6) set what a fresh token costs; a price ratio only says how much less or more another kind of token of the same model costs. Whatever margin the provider takes therefore largely cancels out, as long as it is the same on every token kind. That is the weak point. Between Fable 5 and Fable 5.1 the input price stayed at 10 USD while the cache-read price fell from 1 to 0.25: under this rule the cached tokens of Fable 5.1 take a quarter of the energy, which is a pricing decision and not a measured fact. Section 7 shows the result with a flat 0.1 instead.

Factor sets v0.2-f1 and v0.2-f2 charged every cache read at 0.1 of a fresh token and every cache write at 1. The prices in v0.2-f1 already put Opus 5.5 and Fable 5.1 below 0.1; the flat value went unexamined until the first month's report showed cache reads carrying most of the energy.

## 6. Calibration

The two per-token values and the attention coefficient are set so that the chain lands near published per-prompt figures. None of them is a Claude model. Google publishes neither the token counts nor the model of its median prompt, so the 500 tokens in and 250 out below are this method's assumption.

| Figure | Published | This method |
|---|---|---|
| Google, median Gemini Apps text prompt, production (data May 2025, published August 2025) | 0.24 Wh | 0.28 Wh at 500 tokens in, 250 out |
| Google, the same prompt, accelerators only, highly utilised benchmark machines in the 10 % most efficient data centres | 0.10 Wh | 0.11 Wh |
| Epoch AI, GPT-4o, an estimate for a 500-token answer (February 2025) | 0.30 Wh | 0.36 Wh at 200 tokens in, 500 out |
| Epoch AI, an estimate for 10,000 tokens in, 500 out | about 2.4 Wh | 2.98 Wh |
| Epoch AI, an estimate for 100,000 tokens in, 500 out | about 40 Wh | 40.0 Wh |

Every row is computed at a provisioning factor of 2.2 and a PUE of 1.14. The two Google rows define the provisioning factor, so their agreement is not a test. Epoch's figures are modelled estimates, not measurements; Epoch itself gives a range from about 0.1 Wh to a few Wh for a typical query. The last row sets the attention coefficient.

Three values fitted to five figures from two sources is a loose fit. The method is accepted while it stays within a factor of two of every figure, and that factor of two is the energy band in section 7. When a better figure is published, the values are fitted again; the structure of the chain stays.

The attention coefficient comes from a single estimate at 100,000 tokens. Agentic requests often read several hundred thousand cached tokens, so for them the term is an extrapolation.

## 7. Uncertainty

Every figure comes with a band. Energy may be half or twice the central value, the calibration's factor of two. The grid may be anywhere from 0.11 to 0.64 kg CO2e per kWh, because the region where a request runs is not known (section 8). The two are compounded: the low figure takes the low energy and the low grid, the high figure the high of each. For carbon that makes the band about 0.16 to 3.7 times the central value. Water takes the energy band and its own two ranges in the same way. The band is a judgement range, not a confidence interval.

The band does not cover the assumptions the method names as weakest. The table shows the worked example of section 9 with each of them changed alone.

| Assumption changed, the rest kept | Energy | Change |
|---|---|---|
| Cache read at 0.1 of fresh input for every model | 71.7 Wh | +27 % |
| Cache write at the energy of fresh input | 52.9 Wh | -7 % |
| Without the long-context term | 26.9 Wh | -53 % |
| Frontier class factor 2 instead of 3 | 37.8 Wh | -33 % |
| Frontier class factor 5 instead of 3 | 94.4 Wh | +67 % |
| Fast mode at the energy of standard mode | 56.6 Wh | none, the request is not in fast mode |

The monthly report shows the same table for the month's usage.

## 8. Region and carbon view

Anthropic lists AWS, Google Cloud and Azure as worldwide subprocessors and does not say where a request runs, and the telemetry carries no region. The estimate therefore uses an assumed region, `anthropic-global`: the US average grid as the central value, the AWS fleet PUE, and the water values in section 4. The name is this method's label, not a region Anthropic offers.

The carbon view is location-based: what the grid emitted to make the electricity. Three other views are not reported. A market-based figure would depend on the provider's energy certificates, which are not published per customer. A provider-specific figure needs a published fleet intensity, and there is none. An hourly view needs the share of carbon-free energy (CFE) per region, also not published. When the provider publishes any of them, it is added as a further column next to the location-based one, not instead of it.

Embodied hardware is reported on its own line, on top of the location-based figure and never inside it.

## 9. Worked example

One Opus 5.5 request in a coding session: 2,000 fresh input tokens, 5,000 written to the one-hour cache, 400,000 read from the cache, 1,500 output tokens.

| Step | Factor set v0.3-f2 |
|---|---|
| Shares | cache read 0.20 ÷ 4 = 0.05; one-hour cache write 8 ÷ 4 = 2 |
| Input-equivalent tokens | 2,000 + 5,000 × 2 + 400,000 × 0.05 = 32,000 |
| Attention pairs | 7,000 × 400,000 + 7,000² ÷ 2 + 1,500 × 407,000 + 1,500² ÷ 2 = 3.436 billion |
| Active energy | (32 × 0.10 + 1.5 × 0.25 + 3.436 × 1.15) × 3 = 22.58 Wh |
| Energy | 22.58 × 2.2 × 1.14 = 56.6 Wh, band 28.3 to 113.3 Wh |
| Emissions | 56.6 Wh × 0.35 = 19.8 g CO2e, band 3.1 to 72.5 g; embodied hardware 2.4 g on top |
| Water | 56.6 Wh ÷ 1.14 × 0.36 + 56.6 Wh × 4.52 = 0.27 litres, band 0.09 to 0.63 litres |
| List cost | 0.008 + 0.040 + 0.080 + 0.030 = 0.158 USD at list price |

The long-context term is 53 % of this request's energy. Under v0.2-f3, which had no such term and charged the cache write at 1, the same request came to 23.3 Wh; under v0.2-f2, 38.5 Wh. In fast mode it would take 113.3 Wh and cost twice as much. With no cache at all, all 407,000 prompt tokens computed fresh, the method puts it at about 1,031 Wh: the cache saves most of the energy of such a request, under this method's assumptions.

## 10. Factor sets and versions

Every value a month's figures depend on is frozen in a factor set, a JSON file in [factorsets](factorsets/). A set never changes once it has been used; a change to any value makes a new set with a new id. Every reported figure names the set it was computed with, and a comparison between months computed with different sets says so. The monthly report is internal; the method and the sets are public.

The current month and the one before are recomputed every morning with the current set; older months stay as they were reported. When a month that was already reported is recomputed under a new set, both figures are kept: the report shows the first one beside the new one and says that the change comes from the factors, not from the usage.

The id carries the methodology version and a running number: v0.3-f1 is the first set under methodology 0.3. The methodology version changes when the calculation changes, the set number when a value does. Methodology 0.2 and the sets v0.2-f1 to v0.2-f3 are the internal version this public one grew out of. The field `metodikaVersion` in a set names the version of the shared base values, which is still 0.2.

| Set | Date | Change |
|---|---|---|
| v0.2-f1 | 30 October 2026 | the first set |
| v0.2-f2 | 25 November 2026 | a one-hour cache write is priced at its own list price, 2 times fresh input instead of 1.25; energy unchanged |
| v0.2-f3 | 1 December 2026 | the cache-read share is each model's price ratio instead of 0.1 for every model; Fable and Mythos 5.2 priced |
| v0.3-f1 | 1 December 2026 | methodology 0.3: the price rule both ways, the long-context term, water on IT energy, the embodied proxy, eGRID2023, AWS 2025 and LBNL 2024 values, fast mode |
| v0.3-f2 | 22 December 2026 | Opus 5.6 and Sonnet 5.6 priced; no other value changed |

## 11. What the figures support

The figures support statements about what was done and what was estimated: that an organisation estimates the footprint of its AI use with this method, naming the factor set, or that a use case's estimate fell by a stated percentage against a stated baseline month, both estimated with the same factor set and the same telemetry coverage. A change of factor set is never a reduction.

They do not support claims about a property, such as green, sustainable or carbon-neutral AI, nor any claim that rests on offsets. Rules on environmental claims apply, such as EU Directive 2024/825 for claims made to consumers and the FCA anti-greenwashing rule for FCA-authorised firms; take your own legal advice on how they apply to you.

## 12. Limitations

- It is an estimate, not a measurement. The per-token values are calibrated on figures for other providers' models, two of them modelled estimates; Anthropic's hardware and serving are not public.
- The long-context term rests on one estimate at 100,000 tokens and is extrapolated beyond it.
- The class factors are an assumption with no published source.
- The price rule assumes the provider's margin is the same on every token kind of a model. Repricing shows it need not be.
- Newer Claude models (4.7 and later) use a tokenizer that makes about 30 % more tokens for the same text. Energy is computed per token processed, so no correction is needed for the energy itself, but per-request and per-task comparisons across a model change are confounded by it.
- The region is unknown. The grid band covers that; the central value does not.
- Water figures mix bases: AWS reports water withdrawn, Google and LBNL water consumed. Off-site water is the least certain value.
- The embodied proxy comes from one provider's figure for one kind of prompt.
- Only products that send telemetry are counted, and thinking is assumed to be inside the output count.

## 13. Related standards

- Green Software Foundation, Software Carbon Intensity (SCI) for AI: SCI is operational emissions plus embodied emissions, per functional unit. This method gives the operational term and an embodied proxy; its functional unit is the request, and section 3 gives the figure per token as well.
- GHG Protocol, Corporate Value Chain (Scope 3) Standard, category 1; the location-based view follows the terms of the Scope 2 Guidance.
- ISO/IEC 30134-2 (PUE) and 30134-9 (WUE) for the data centre metrics.

## 14. Sources

- Google, Measuring the environmental impact of delivering AI at Google scale, August 2025. <https://arxiv.org/abs/2508.15734> and <https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference>
- Epoch AI, How much energy does ChatGPT use?, February 2025. <https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use>
- Wilkins, Keshav and Mortier, HotCarbon 2024: a model of LLM inference energy needs an input-times-output term. <https://arxiv.org/abs/2407.04014>
- Anthropic, Pricing, as of 22 December 2026. <https://platform.claude.com/docs/en/about-claude/pricing>
- Anthropic, Claude Code monitoring. <https://code.claude.com/docs/en/monitoring-usage>
- US EPA, eGRID2023 rev2, summary tables. <https://www.epa.gov/egrid/summary-data>
- Amazon, 2025 Sustainability Report, AWS summary: PUE 1.14 and WUE 0.12 litres withdrawn per kWh of IT load in 2025. <https://sustainability.aboutamazon.com/2025-aws-summary.pdf>
- Google, 2026 Environmental Report: fleet PUE 1.09 in 2025. <https://sustainability.google/reports/google-2026-environmental-report/>
- Microsoft, data centre efficiency: PUE 1.17 and WUE 0.27 in FY25. <https://datacenters.microsoft.com/sustainability/efficiency/>
- Shehabi et al., 2024 United States Data Center Energy Usage Report, LBNL: on-site and indirect water. <https://eta-publications.lbl.gov/sites/default/files/2024-12/us_data_center_energy_usage_report_lbnl-2001637.pdf>
- Li, Yang, Islam and Ren, Making AI Less "Thirsty", 2023: US average water consumed per kWh. <https://arxiv.org/abs/2304.03271>
- Mistral AI, lifecycle analysis of Mistral Large 2, July 2025. <https://mistral.ai/news/our-contribution-to-a-global-environmental-standard-for-ai>

Product and model names are trademarks of their owners. This methodology is independent and not endorsed by Anthropic, Google, OpenAI or any other provider.

Maintained by Lundegaard a.s. Corrections and questions are welcome as issues or pull requests.
