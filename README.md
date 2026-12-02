# eSIM Network Atlas

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24743612.svg)](https://doi.org/10.5281/zenodo.24743612)

Open, sourced data on mobile SIM rules and eSIM networks, published by [PikaSim](https://pikasim.com/esim-networks).

- **SIM registration laws by country:** whether a local SIM needs ID, ID plus a fingerprint or face scan, or nothing,
  for 142 countries, each with its source and the date it was last checked. Plus VPN legality, telecom data
  retention and data protection law where we have a sourced answer.
- **eSIM networks:** the mobile networks that issue travel eSIMs, who owns them (in the company's own words or a
  government record, linked), and the countries where their traffic reaches the internet.

Browse it on the web:

- https://pikasim.com/sim-registration-laws-by-country (every country, with a "What changed" list)
- https://pikasim.com/esim-networks (networks, owners, where traffic exits)
- https://pikasim.com/esim-networks/method (how every number is counted and sourced)

This repository is a mirror of those pages' open data. It is updated weekly, so the commit history shows exactly
what changed and when.

## Files

| File | What it holds |
|---|---|
| [`data/sim-registration-laws.csv`](data/sim-registration-laws.csv) | One row per country. Same file as https://pikasim.com/sim-registration-laws-by-country.csv |
| [`data/esim-network-facts.json`](data/esim-network-facts.json) | Countries (all four rules with full source lists, local networks, exit countries, counted support reports) and networks (ownership, government records, transparency reports). Same data as https://pikasim.com/esim-networks/data.json |

### CSV columns

| Column | Meaning |
|---|---|
| `country_code` | ISO 3166-1 alpha-2 |
| `country` | English name |
| `local_sim_registration` | `biometric` (ID plus fingerprint or face scan), `id` (ID or passport), `none` (no ID), or empty when not verified |
| `sim_summary` | One or two sentences stating the rule, as the sources state it |
| `sim_since` | Year the current rule started, when known |
| `sim_pending_change` | An announced or pending change, with its status and date |
| `vpn` | `legal`, `restricted`, `banned`, or empty |
| `data_retention` | Telecom metadata retention: `mandatory`, `none`, `struck_down` (by a court), or empty |
| `data_protection_law` | Name and year of the main law, when there is one |
| `sources` | Space-separated source URLs for the SIM rule |
| `as_of` | Date the row was last checked (YYYY-MM-DD) |

### JSON

Each rule in `countries[].rules` is `{ summary, value, asOf, kind, sources[] }`. `kind` says what backs it:
`government_record`, `law`, `company_statement` or `research` (a credible secondary source such as Freedom House,
DLA Piper or Privacy International). Each source is `{ url, title, publisher, accessed }`.

`countries[].supportReports` are counts from conversations with PikaSim support, shown only when 5 or more
different customers reported the same thing. No customer data is in this file.

## Rules we follow

- Every fact has a source and a check date. Government records about a named network are quoted and linked, never
  paraphrased into a judgement.
- Photo capture alone is not counted as biometric. Only fingerprint or face matching against a database is.
- We do not name or rate other eSIM sellers.
- PikaSim's own rule is stated as ours: we never sell a plan that exits through Hong Kong, China or Russia.

Full method: https://pikasim.com/esim-networks/method

## Licence and citation

[CC BY 4.0](LICENSE). Reuse it for anything, including commercially, with a credit to PikaSim and a link to
https://pikasim.com/esim-networks (or to the SIM registration page if that is what you used). Citation details
are in [`CITATION.cff`](CITATION.cff); GitHub shows a "Cite this repository" button for it.

DOI: [10.5281/zenodo.24743612](https://doi.org/10.5281/zenodo.24743612) (always the newest version; each monthly
release is archived on Zenodo with its own version DOI).

## Corrections

Found a rule that is wrong or out of date? Open an issue with the country and a source, or email
support@pikasim.com. Corrections are checked against the source and appear on the site and here.

Disclosure: PikaSim sells travel eSIMs. That is why we track this, and why every fact carries its source so you
do not have to take our word for it.
