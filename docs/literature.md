# FlamMap / MTT: research and citation context

The 2002 minimum-travel-time paper describes the growth algorithm; the 2006 FlamMap overview places it within a broader mapping and treatment-planning system. Keep algorithm, application and stochastic ensemble products distinct.

## Reviewed starting points

- [Official MTT help](https://owfflammaphelp62.firenet.gov/Runs/Minimum_Travel_Time_Tab.htm)
- [FlamMap capabilities paper](https://research.fs.usda.gov/treesearch/download/25948.pdf)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [Fire growth using minimum travel time methods](https://doi.org/10.1139/x02-068) — Mark A. Finney (2002).
- [An Overview of FlamMap Fire Modeling Capabilities](https://openalex.org/W1580078593) — Mark A. Finney (2006).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:24:48.346269+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2002 · W2025693723](https://openalex.org/W2025693723) | 14 | 17 | 433 / 433 |
| [2006 · W1580078593](https://openalex.org/W1580078593) | 6 | seed has no DOI; Crossref lookup not attempted | 547 / 547 |

Across these seeds: **20 distinct indexed references**,
**829 distinct indexed citing works**, and **999 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [Інтелектуальна система підтримки прийняття рішень у сфері цивільного захисту при ліквідації пожеж](https://doi.org/10.33445/sds.2026.16.4.28) — Ganna Proniuk; Tеtiana Stytsenko; Ігор Шакирович Невлюдов; О. В. Мамонтов; І. І. Хондак (2026).
- [pyO3F—A Python Framework for Wildfire-Related Optimization, Part I: Design and Fundamentals](https://doi.org/10.1007/978-3-032-03108-2_3) — Filipe Alvelos (2026).
- [iFire AI: AI-powered Wildfire Simulation and 3D Immersive Visualisation](https://doi.org/10.24963/ijcai.2026/804) — Renhao Huang; Lara Clemente; Mario Flores Gonzalez; Yang Song; Greg Drummond; Gonzalo Herrera; Jason John Sharples; Michael J. Ostwald; Maurice Pagnucco; Ali Asadipour; Dennis Del Favero (2026).
- [Wind and Slope Effects on Wildland Fire Spread: A Review of Experimental, Empirical, Mathematical, and Physics-Based Models](https://doi.org/10.3390/fire9030100) — Suhaib M. Hayajneh; Mohammad I. Alzghoul; Jamal Naser (2026).
- [WildfireKR: An LLM-Agent Decision Support Framework for Autonomous Wildfire Spread Simulation in South Korea](https://doi.org/10.1109/access.2026.3683905) — Eungyu Park; Jangwon Park; Taehun Kim (2026).
- [Wildfire damages and the cost-effective role of forest fuel treatments](https://doi.org/10.1126/science.aea6463) — Frederik Strabo; Calvin Bryan; Matthew Reimer (2026).
- [Wildfire Response Decision Making, Risk, and Interactions with Fuels Management in California](https://openalex.org/W7213483756) — Andrew S. Johnson (2026).
- [Wildfire Natech accidents in the wildland-industrial interface: Exposure pathways analysis](https://doi.org/10.1016/j.ress.2026.112771) — Simona Dossi; Elsa Pastor; Alba Àgueda; Pascale Vacca; Eulàlia Planas (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
