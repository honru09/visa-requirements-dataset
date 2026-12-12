# Visa Requirements Dataset — every passport × every destination

A machine-readable matrix of visa requirements for ordinary passports: **199 passports × 199 destinations = 39,402 routes**, each with a requirement status and, where the official source states one, a maximum stay.

Maintained by [visafreely.com](https://visafreely.com), where every route also has a human-readable page (e.g. [Japan passport → Cape Verde](https://visafreely.com/visa/japan/cape-verde/)).

## What changed (2026-12-12)

This repository now publishes the **basic columns only**: `status` and `max_stay_days`. The full verified layer — the official source behind every route, verification dates, entry conditions, passport validity rules and change alerts — is served through the [visafreely API](https://visafreely.com/for-business/), updated as rules change instead of as a static file.

Snapshots published before this change remain available under the licence stated in those releases; nothing here revokes them. From this release on, the basic dataset is **CC BY-NC 4.0** (non-commercial use with attribution to visafreely.com). Commercial use of the full verified data is via the API plans.

## Files

- `visa-requirements.csv` — the basic matrix, one row per route.
- `visa-requirements.json` — the same data as a JSON array.

## Columns

| Column | Meaning |
|---|---|
| `passport_code` / `passport` | ISO 3166-1 alpha-2 code and name of the passport country (plus HK/MO as separate passport entries) |
| `destination_code` / `destination` | Code and name of the destination |
| `status` | One of: `visa free`, `visa on arrival`, `e-visa`, `eta`, `visa required`, `no admission` |
| `max_stay_days` | Maximum stay in days as published by the official source; empty when the source publishes none |

Scope: ordinary passports, short tourist/short-visit entry. Work, study, residence and diplomatic/official passports follow different rules and are out of scope.

## Provenance and licence

The seed layer derives from the open [passport-index-dataset](https://github.com/ilyankou/passport-index-dataset) (MIT), snapshot February 2026. Corrections and verification are original work by visafreely: 39,386 of 39,402 routes are verified against official government sources, with corrections in a public changelog on visafreely.com.

- Basic dataset (this release): **CC BY-NC 4.0** — non-commercial use, credit visafreely.com.
- Seed portions remain under the upstream MIT licence.
- Full verified dataset + API: https://visafreely.com/for-business/

## Caveats

Visa rules change constantly. Always confirm with the destination's official source before travelling. Found an error? The pair pages on visafreely.com name the source behind every verified claim — issues and pull requests are welcome.
