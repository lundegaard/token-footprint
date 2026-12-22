# Token footprint

How Lundegaard estimates the electricity, emissions and water behind its use of AI models, from the tokens each request consumes.

- [METHODOLOGY.md](METHODOLOGY.md) is the method: status and use, boundary, data, the calculation, every factor with its source and range, calibration, uncertainty, a worked example and the limitations.
- [factorsets](factorsets/) holds every factor set that reported figures have been computed with, frozen. The current one is [v0.3-f2](factorsets/v0.3-f2.json).
- [examples/test-vectors.json](examples/test-vectors.json) gives single requests with the figures the current set produces, so that another implementation can check itself.
- [CHANGELOG.md](CHANGELOG.md) says what changed and why.

The current version is methodology 0.3 with factor set v0.3-f2, from 22 December 2026. It is a working version and will change as better figures are published. It is an estimate, not a measurement, and has not been assured by a third party.

## Changes

Changes come as pull requests. A change to any factor value adds a new factor set and leaves the existing ones as they are, because reported figures cite them by id.

## Factor set format

Fields that a set does not have are absent: the sets before v0.3-f1 lack everything marked 0.3.

| Field | Meaning |
|---|---|
| `factorSet` | the id: methodology version and a running number |
| `methodology` | the version of this methodology (0.3); absent in the sets of methodology 0.2 |
| `metodikaVersion` | the version of the shared base values the set takes its energy, classes and region from |
| `generatedAt` | the date the set was generated |
| `energy.whPer1kIn`, `energy.whPer1kOut` | Wh per 1,000 fresh input and output tokens, mid-size model |
| `energy.provisioning` | the overhead around the accelerators, before PUE |
| `energy.cacheReadShare` | a number for every model, or `"list-price"`: each model's cache-read price over its fresh input price |
| `energy.cacheWriteShare` | a number for every model, or `"list-price"` (0.3): each model's five-minute and one-hour write prices over its fresh input price |
| `energy.whPerBillionPairs` | 0.3: the long-context term, active Wh per billion attention pairs, mid-size model |
| `embodiedKgPerKwh` | 0.3: the embodied hardware proxy, kg CO2e per kWh |
| `classes` | the class factors; `flash` and `pro` are the small and mid classes of the methodology |
| `classMap` | regular expressions on the model id that pick a class; the first match wins |
| `region.key` | the assumed region, `anthropic-global`, a label of this method |
| `region.gridIntensity` | kg CO2e per kWh, location-based |
| `region.pue` | power usage effectiveness |
| `region.cfe`, `region.providerFleet` | the carbon-free energy share and the provider's fleet intensity; null, as neither is published |
| `region.wueSite`, `region.wueSource` | water on site and off site, litres per kWh |
| `region.wueSiteBasis` | 0.3: `"it"` when on-site water is per kWh of IT energy; absent means per kWh of facility energy |
| `band` | the energy multipliers, the grid range, and from 0.3 the on-site and off-site water ranges |
| `prices` | list prices in USD per million tokens, matched on the model id in order, the first match winning; `priceCacheWrite` is the five-minute write and `priceCacheWrite1h` the one-hour write (absent in v0.2-f1) |
| `prices[].fastMultiplier` | 0.3: fast mode's price, and energy, against the standard one; absent where the model has no fast mode |
| `prices[].longContextAbove`, `prices[].longContextMultiplier` | 0.3: a prompt above this many tokens pays this multiple of every price |
| `prices[].asOf` | the date the price was read |
| `inputs` | SHA-256 hashes of the internal data files the set was generated from; they let the maintainers detect a value that changed without a new id, and cannot be checked from this repository |

## Licence

The documents (METHODOLOGY.md, README.md, CHANGELOG.md) are licensed under [CC BY 4.0](LICENSE-DOCS.md). The factor sets and the test vectors are licensed under the [MIT licence](LICENSE).

Product and model names are trademarks of their owners. This methodology is independent and not endorsed by any provider.
