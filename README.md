# Visa Requirements Dataset — every passport × every destination

A machine-readable matrix of visa requirements for ordinary passports: **199 passports × 199 destinations = 39,402 routes**, each with a requirement status and, where the official source states one, a maximum stay.

Maintained by [visafreely.com](https://visafreely.com), where every route also has a human-readable page (e.g. [Japan passport → Cape Verde](https://visafreely.com/visa/japan/cape-verde/)).

## What changed (v2.0, 2026-12-24)

This repository now publishes a **lagged quarterly snapshot, basic columns only**: `status` and `max_stay_days`. Current snapshot: **2026-12-22**; the next refresh is not before **2027-03-22**. The snapshot is not updated between quarterly releases.

The live data — the official source behind every route, verification dates, entry conditions, passport validity rules and change alerts, updated as rules change — is served through the [visafreely API and data licence](https://visafreely.com/for-business/): Sandbox free (200 lookups/month), Starter $49/month, Growth $149/month, Data License from $2,990/year. If you are building a product on this data, that is the supported route.

## Licence

- **From v2.0 (2026-12-24) on: CC BY-NC 4.0** — non-commercial use with attribution to visafreely.com. See [LICENSE](LICENSE).
- **Historical snapshots keep their original licence.** Releases and commits published before 2026-12-12 stated CC BY 4.0 for the verification layer, and the 2026-12-12 basic-columns release stated CC BY-NC 4.0; nothing in v2.0 revokes or relicenses those earlier snapshots.
- Seed portions derive from the open [passport-index-dataset](https://github.com/ilyankou/passport-index-dataset) (MIT), snapshot February 2026, and remain under the upstream MIT licence.
- Commercial use of current data: https://visafreely.com/for-business/

## Files

- `visa-requirements.csv` — the lagged basic matrix, one row per route.
- `visa-requirements.json` — the same data as a JSON array.

## Columns

| Column | Meaning |
|---|---|
| `passport` / `passport_code` / `passport_slug` | Passport country name, ISO 3166-1 alpha-2 code (plus HK/MO as separate passport entries), visafreely slug |
| `destination` / `destination_code` / `destination_slug` | Destination name, code, slug |
| `status` | One of `F` visa free, `A` visa on arrival, `E` e-Visa, `T` ETA, `R` visa required, `N` no admission |
| `status_label` | Human-readable status |
| `max_stay_days` | Maximum stay in days as published by the official source; empty/null when the source publishes none |
| `pair_url` | Live route page on visafreely.com (always the freshest version) |

Scope: ordinary passports, short tourist/short-visit entry. Work, study, residence and diplomatic/official passports follow different rules and are out of scope.

## Provenance

Corrections and verification are original work by visafreely: 39,386 of 39,402 routes are verified against official government sources, with corrections in a public changelog on visafreely.com. The snapshot does not include the official sources or verification dates — those are part of the paid API/licence layer.

## Caveats

Visa rules change constantly, and this snapshot lags by design. Always confirm with the destination's official source before travelling. Found an error? The pair pages on visafreely.com name the source behind every verified claim — issues and pull requests are welcome.
