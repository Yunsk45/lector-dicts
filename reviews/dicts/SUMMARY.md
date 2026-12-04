# Dictionary Quality Audit Summary — All 30 Languages

- **Repository:** `Yunsk45/lector-dicts` (read-only audit against latest GitHub releases matching `ReaderApp/dict.env`)
- **Audit Date:** 2026-12-04
- **Scope:** **30 languages**, **15,000** distinct sampled entries (`500` most frequent resolved entries per language), backed by **7,029,404** entries, **9,503,578** senses, **21,456,780** inflections, and **2,174,091** related forms (**3920.0 MB** uncompressed across all 30 SQLite DBs)

---

## Executive Summary

Across the 15,000 most frequent resolved dictionary entries in `lector-dicts`, **1,215 entries (8.10% aggregate)** exhibit at least one user-facing defect under the 5-category rubric (totaling **1,445** category occurrences due to multi-category overlaps).

- **Median defect rate:** **8.6%** (between `tr`/`hbo` at `8.4%` and `ru`/`de` at `8.8%`)
- **Mean defect rate:** **8.10%**
- **Range:** **1.0%** ([Esperanto (`eo`)](./eo.md), `5 / 500`) to **19.2%** ([Japanese (`ja`)](./ja.md), `96 / 500`)
- **Defect breakdown by category (across all 15,000 sampled entries):**
  1. **Wrong or missing first sense (`wrong_or_missing_first_sense`):** **940** (65.1% of all category hits; present in all 30 languages)
  2. **Broken lemma or inflection link (`broken_lemma_or_inflection_link`):** **298** (20.6% of all category hits)
  3. **Wrong part of speech (`wrong_pos`):** **197** (13.6% of all category hits)
  4. **Junk entry (`junk_entry`):** **4** (`bn` `ভোট`, `el` `δε`, `ko` `는`, `ar` `الخاصة`)
  5. **Encoding / unrendered markup problem (`encoding_problem`):** **6** (`pl` `#182 stanie` & `#299 prawda`, `grc` `#066 τε`, `ja` `#193 どこ`, `hbo` `#077 ירושל͏ם`, `uk` `#367 росія`)

**Primary systemic takeaway:** Structural SQLite integrity across the fleet is remarkably clean (`0` empty glosses, `0` NULL POS rows, and `0` orphaned inflections across all 30 databases; `0` zero-sense entries in 29 of 30 databases, with `af` alone holding `3` zero-sense entries targeted by `4` inflection rows). Nearly all user-facing defects trace back to **missing build-time frequency ranking**: **27 of 30 databases** leave `entries.rank = NULL` on every row (`0` of 30 databases set `sensesRanked = true`), leaving raw alphabetical Wiktionary section/POS ordering and `rowid` tie-breaks to surface letter names (`[character]`), proper nouns (`[name]`), `[syllable]` headers, Classical glosses, and rare dialectal homographs ahead of core top-500 vocabulary.

---

## Master Quality Ranking (30 Languages, Best to Worst)

Ranked by calibrated sample **Error Rate** ascending, breaking ties by **Top-500 Coverage** descending and then **Total Defect Category Hits** ascending.

Tiers: **A** (`< 3.0%`), **B** (`3.0%–7.9%`), **C** (`8.0%–14.9%`), **D** (`>= 15.0%`). Languages with raw corpus top-500 DB coverage below `91%` (`ko`, `he`, `bn`) carry a **`(cov caveat)`** badge because many high-frequency eojeols/proclitics are omitted from direct single-token lookup.

| Rank | Language | Release | Entries | Defective | Error Rate (95% CI) | 1st Sense | POS | Links | Junk | Enc | Top-500 Cov | Tier |
| ---: | --- | --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | [Esperanto (`eo`)](./eo.md) | `dict-eo-2026-11-13` | 134,553 | 5 / 500 | **1.0%** (0.4%–2.3%) | 4 | 0 | 1 | 0 | 0 | 95.6% | A |
| 2 | [Czech (`cs`)](./cs.md) | `dict-cs-2026-11-13b` | 68,780 | 15 / 500 | **3.0%** (1.8%–4.9%) | 13 | 2 | 3 | 0 | 0 | 98.8% | B |
| 3 | [Indonesian (`id`)](./id.md) | `dict-id-2026-11-13` | 34,999 | 17 / 500 | **3.4%** (2.1%–5.4%) | 16 | 5 | 1 | 0 | 0 | 98.4% | B |
| 4 | [Afrikaans (`af`)](./af.md) | `dict-af-2026-11-25b` | 10,220 | 18 / 500 | **3.6%** (2.3%–5.6%) | 17 | 1 | 0 | 0 | 0 | 100.0% | B |
| 5 | [Hungarian (`hu`)](./hu.md) | `dict-hu-2026-11-13` | 72,565 | 19 / 500 | **3.8%** (2.4%–5.9%) | 18 | 2 | 1 | 0 | 0 | 95.4% | B |
| 6 | [Latin (`la`)](./la.md) | `dict-la-2026-12-02c` | 834,545 | 20 / 500 | **4.0%** (2.6%–6.1%) | 19 | 7 | 0 | 0 | 0 | 99.8% | B |
| 7 | [Portuguese (`pt`)](./pt.md) | `dict-pt-2026-11-13` | 424,120 | 22 / 500 | **4.4%** (2.9%–6.6%) | 22 | 6 | 0 | 0 | 0 | 99.2% | B |
| 8 | [Dutch (`nl`)](./nl.md) | `dict-nl-2026-11-13` | 137,749 | 27 / 500 | **5.4%** (3.7%–7.7%) | 17 | 1 | 12 | 0 | 0 | 99.8% | B |
| 9 | [French (`fr`)](./fr.md) | `dict-fr-2026-11-13b` | 387,408 | 31 / 500 | **6.2%** (4.4%–8.7%) | 29 | 7 | 2 | 0 | 0 | 99.4% | B |
| 10 | [English (`en`)](./en.md) | `dict-en-2026-11-24` | 1,360,417 | 33 / 500 | **6.6%** (4.7%–9.1%) | 29 | 8 | 4 | 0 | 0 | 100.0% | B |
| 11 | [Hindi (`hi`)](./hi.md) | `dict-hi-2026-11-13` | 36,098 | 33 / 500 | **6.6%** (4.7%–9.1%) | 29 | 5 | 5 | 0 | 0 | 98.8% | B |
| 12 | [Bengali (`bn`)](./bn.md) | `dict-bn-2026-11-13` | 10,099 | 34 / 500 | **6.8%** (4.9%–9.4%) | 29 | 7 | 5 | 1 | 0 | 90.8% | B (cov caveat) |
| 13 | [Polish (`pl`)](./pl.md) | `dict-pl-2026-11-13` | 173,464 | 37 / 500 | **7.4%** (5.4%–10.0%) | 26 | 7 | 12 | 0 | 2 | 99.0% | B |
| 14 | [Biblical Hebrew (`hbo`)](./hbo.md) | `dict-hbo-2026-11-24` | 6,248 | 42 / 500 | **8.4%** (6.3%–11.2%) | 41 | 10 | 0 | 0 | 1 | 100.0% | C |
| 15 | [Turkish (`tr`)](./tr.md) | `dict-tr-2026-11-13` | 41,505 | 42 / 500 | **8.4%** (6.3%–11.2%) | 28 | 4 | 15 | 0 | 0 | 98.0% | C |
| 16 | [Russian (`ru`)](./ru.md) | `dict-ru-2026-11-13` | 427,455 | 44 / 500 | **8.8%** (6.6%–11.6%) | 24 | 11 | 22 | 0 | 0 | 99.4% | C |
| 17 | [German (`de`)](./de.md) | `dict-de-2026-11-15` | 344,769 | 44 / 500 | **8.8%** (6.6%–11.6%) | 25 | 3 | 21 | 0 | 0 | 99.0% | C |
| 18 | [Koine Greek (`grc`)](./grc.md) | `dict-grc-2026-11-13` | 66,059 | 45 / 500 | **9.0%** (6.8%–11.8%) | 44 | 4 | 0 | 0 | 1 | 100.0% | C |
| 19 | [Norwegian (`nb`)](./nb.md) | `dict-nb-2026-11-13` | 76,215 | 45 / 500 | **9.0%** (6.8%–11.8%) | 40 | 2 | 6 | 0 | 0 | 98.4% | C |
| 20 | [Greek (`el`)](./el.md) | `dict-el-2026-11-13` | 81,208 | 46 / 500 | **9.2%** (7.0%–12.1%) | 14 | 4 | 34 | 1 | 0 | 99.8% | C |
| 21 | [Finnish (`fi`)](./fi.md) | `dict-fi-2026-11-13` | 251,209 | 46 / 500 | **9.2%** (7.0%–12.1%) | 22 | 2 | 27 | 0 | 0 | 99.4% | C |
| 22 | [Ukrainian (`uk`)](./uk.md) | `dict-uk-2026-11-13` | 55,652 | 47 / 500 | **9.4%** (7.1%–12.3%) | 21 | 14 | 26 | 0 | 1 | 99.4% | C |
| 23 | [Italian (`it`)](./it.md) | `dict-it-2026-11-13` | 585,745 | 48 / 500 | **9.6%** (7.3%–12.5%) | 39 | 6 | 11 | 0 | 0 | 99.6% | C |
| 24 | [Spanish (`es`)](./es.md) | `dict-es-2026-11-13b` | 773,494 | 49 / 500 | **9.8%** (7.5%–12.7%) | 41 | 8 | 12 | 0 | 0 | 99.6% | C |
| 25 | [Hebrew (`he`)](./he.md) | `dict-he-2026-11-24` | 14,379 | 51 / 500 | **10.2%** (7.8%–13.2%) | 37 | 4 | 15 | 0 | 0 | 87.4% | C (cov caveat) |
| 26 | [Mandarin Chinese (`zh`)](./zh.md) | `dict-zh-2026-11-13b` | 147,050 | 55 / 500 | **11.0%** (8.5%–14.0%) | 55 | 0 | 0 | 0 | 0 | 99.2% | C |
| 27 | [Korean (`ko`)](./ko.md) | `dict-ko-2026-11-13` | 51,632 | 58 / 500 | **11.6%** (9.1%–14.7%) | 43 | 10 | 14 | 1 | 0 | 67.8% | C (cov caveat) |
| 28 | [Swedish (`sv`)](./sv.md) | `dict-sv-2026-11-13` | 303,289 | 59 / 500 | **11.8%** (9.3%–14.9%) | 37 | 1 | 23 | 0 | 0 | 99.8% | C |
| 29 | [Arabic (`ar`)](./ar.md) | `dict-ar-2026-11-24b` | 26,521 | 87 / 500 | **17.4%** (14.3%–21.0%) | 78 | 8 | 11 | 1 | 0 | 93.6% | D |
| 30 | [Japanese (`ja`)](./ja.md) | `dict-ja-2026-11-13` | 91,957 | 96 / 500 | **19.2%** (16.0%–22.9%) | 83 | 48 | 15 | 0 | 1 | 94.2% | D |
| — | **All 30 Languages Total** | — | **7,029,404** | **1,215 / 15,000** | **8.10% mean (8.6% med)** | **940** | **197** | **298** | **4** | **6** | **97.0% avg** | — |

---

## Tier Breakdown & Quality Profiles

- **Tier A (`< 3.0%`) — 1 language (`eo` 1.0%):**
  - [Esperanto (`eo`)](./eo.md) leads the fleet cleanly (`5 / 500`), owing to unambiguous agglutinative stems and nearly one-to-one POS assignments. Only 4 letter/compass abbreviations (`ne`, `se`, `do`, `ho`) and 1 `nomiĝas -> mia nomo estas` inflection tie-break mar the sample.
- **Tier B (`3.0%–7.9%`) — 12 languages (`cs` 3.0% through `pl` 7.4%, including `bn` at 6.8% with coverage caveat):**
  - [Czech (`cs`)](./cs.md), [Indonesian (`id`)](./id.md), [Afrikaans (`af`)](./af.md), [Hungarian (`hu`)](./hu.md), [Latin (`la`)](./la.md), [Portuguese (`pt`)](./pt.md), [Dutch (`nl`)](./nl.md), [French (`fr`)](./fr.md), [English (`en`)](./en.md), [Hindi (`hi`)](./hi.md), and [Polish (`pl`)](./pl.md) combine strong coverage (`95.4%–100.0%`) with mostly unranked `S0` homograph noise (`af` has 0 broken links; `la` and `pt` have 0 broken links; `nl` and `pl` each show `12` inflection tie-break collisions).
  - [Bengali (`bn`)](./bn.md) (`6.8%`) places in Tier B on matched entries, but holds the smallest Wiktionary database in the fleet (`10,099` entries) and resolves only **`90.8%`** of raw top-500 corpus tokens (`46` unresolved, ~`19` genuine missing words/inflections after runtime clitics).
- **Tier C (`8.0%–14.9%`) — 15 languages (`hbo` 8.4% through `sv` 11.8%, including `he` 10.2% & `ko` 11.6% with coverage caveats):**
  - **Inflection-link hotspots:** [Greek (`el`)](./el.md) (`34` broken links, predominantly feminine/neuter paradigm collisions on `η`/`τα`), [Finnish (`fi`)](./fi.md) (`27`, pronoun/negative-verb paradigm collisions), [Ukrainian (`uk`)](./uk.md) (`26`, led by 19 `{{uk-personal pronouns}}` links routing to `я`), [Swedish (`sv`)](./sv.md) (`23`, led by 17 `{{sv-pronouns}}` links routing to `de` plus split `i/languages m to z`), [Russian (`ru`)](./ru.md) (`22`, unranked inflection/pronoun tie-breaks), and [German (`de`)](./de.md) (`21`, case-folded capitalization + unranked inflection collisions like `sie`, `er`, `wir`, `eine`).
  - **Sense-ranking / IPA / source-specific hotspots:** [Turkish (`tr`)](./tr.md) (`8.4%`), [Ancient Greek (`grc`)](./grc.md) (`9.0%`, `5,049` MorphGNT ranks help links succeed `0` broken, but `44` `S0` hijacks remain), [Norwegian Bokmål (`nb`)](./nb.md) (`9.0%`, `#001 i` loses preposition `"in"` to `i/languages m to z`), [Italian (`it`)](./it.md) (`9.6%`, `#014 i` split subpage + `76.7%` of `inflections` keeping editorial stress marks like `sìa`), [Spanish (`es`)](./es.md) (`9.8%`, `her`/`e` hijacks + demonstrative cross-links), [Biblical Hebrew (`hbo`)](./hbo.md) (`8.4%`, OSHB `ownWeight` homograph ranking + `U+034F` on `ירושל͏ם`), and [Chinese (`zh`)](./zh.md) (`11.0%`, `55` Classical/paleographic `S0` hijacks and `14` polyphone IPA mismatches because `sensesRanked` is unset in `dict-zh-2026-11-13b`).
  - **Agglutinative / proclitic coverage caveats (`he`, `ko`):** [Hebrew (`he`)](./he.md) (`10.2%`, `87.4%` raw cov) misses `59` proclitic forms and collides on unpointed proclitic homographs (`שהם`, `בשם`, `מכל`); [Korean (`ko`)](./ko.md) (`11.6%`, **`67.8%` raw cov**) fails to match `161` of top-500 raw eojeols (`159` particle/copula/verb fusions) and misroutes `11` remaining noun/pronoun eojeols to unrelated verb adnominals.
- **Tier D (`>= 15.0%`) — 2 languages (`ar` 17.4%, `ja` 19.2%):**
  - [Arabic (`ar`)](./ar.md) (`17.4%`) suffers from unvocalized key folding colliding proclitics (`وقد`, `لها`, `فان`, `بلا`), `الـ`-definite forms, unranked inflection tie-breaks (`التي->الة`, `يكون->كون`, `يقول->قول`), bare masdar/participle headers, and `93.6%` raw top-500 coverage.
  - [Japanese (`ja`)](./ja.md) (`19.2%`, highest sample error rate) suffers **44 `[syllable]` S0/POS hijacks** on core hiragana particles/auxiliaries (`の`, `に`, `て`, `は`, `が`, `を`, etc.) alongside `39` other `S0` rank/reading mismatches and `15` broken inflection/form-of links (`94.2%` raw cov).

---

## Top-500 Coverage & Completeness Comparison

Coverage measures how many of the first `500` tokens in each language's frequency corpus (in `ReaderApp/scripts/coverage-corpus-<lang>.txt`, or WLC/`top_words` fallback where flagged) resolve in the SQLite DB via exact key match, `inflections` lookup, or `ReaderApp`-mirrored fallback.

Across all 30 top-500 raw lists (15,000 raw tokens), **452 tokens** were unresolved on direct DB lookup: **344** (76.1%) stem from agglutinative morphology, attached clitics, or corpus-hyphen splits handled at runtime or missing surface-form segmentation (led by `ko` `159`, `he` `59`, `ar` `31`, `ja` `29`, `bn` `27`, `hu` `13`), **59** (~**0.39%** of all top-500 corpus tokens) represent genuinely missing standalone words, abbreviations, or inflection rows, and **49** reflect foreign/code-switching or punctuation/hyphenated corpus tokens.

| Lang | Corpus Source | Cutoff Rank | Exact Hits | Infl Hits | Fallback | Raw Cov % | Raw Unresolved | Genuine Missing (est.) | Aggl / Clitic / Split (est.) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [`ko`](./ko.md) | `coverage-corpus-ko.txt` | 1117 | 225 | 114 | 0 | **67.8%** | 161 | 2 | 159 |
| [`he`](./he.md) | `coverage-corpus-he.txt` | 624 | 382 | 55 | 0 | **87.4%** | 63 | 4 | 59 |
| [`bn`](./bn.md) | `coverage-corpus-bn.txt` | 656 | 380 | 74 | 0 | **90.8%** | 46 | 19 | 27 |
| [`ar`](./ar.md) | `coverage-corpus-ar.txt` | 652 | 329 | 137 | 2 | **93.6%** | 32 | 1 | 31 |
| [`ja`](./ja.md) | `coverage-corpus-ja.txt` | 551 | 435 | 36 | 0 | **94.2%** | 29 | 0 | 29 |
| [`hu`](./hu.md) | `coverage-corpus-hu.txt` | 525 | 475 | 2 | 0 | **95.4%** | 23 | 5 | 13 |
| [`eo`](./eo.md) | `coverage-corpus-eo.txt` | 523 | 477 | 1 | 0 | **95.6%** | 22 | 1 | 5 |
| [`tr`](./tr.md) | `coverage-corpus-tr.txt` | 526 | 470 | 20 | 0 | **98.0%** | 10 | 2 | 7 |
| [`id`](./id.md) | `coverage-corpus-id.txt` | 509 | 492 | 0 | 0 | **98.4%** | 8 | 3 | 4 |
| [`nb`](./nb.md) | `coverage-corpus-nb.txt` | 508 | 492 | 0 | 0 | **98.4%** | 8 | 3 | 3 |
| [`hi`](./hi.md) | `coverage-corpus-hi.txt` | 506 | 494 | 0 | 0 | **98.8%** | 6 | 5 | 0 |
| [`cs`](./cs.md) | `coverage-corpus-cs.txt` | 522 | 471 | 23 | 0 | **98.8%** | 6 | 4 | 1 |
| [`de`](./de.md) | `coverage-corpus-de.txt` | 506 | 495 | 0 | 0 | **99.0%** | 5 | 2 | 0 |
| [`pl`](./pl.md) | `coverage-corpus-pl.txt` | 505 | 492 | 3 | 0 | **99.0%** | 5 | 1 | 0 |
| [`zh`](./zh.md) | `coverage-corpus-zh.txt` | 504 | 496 | 0 | 0 | **99.2%** | 4 | 1 | 3 |
| [`pt`](./pt.md) | `coverage-corpus-pt.txt` | 504 | 496 | 0 | 0 | **99.2%** | 4 | 0 | 0 |
| [`ru`](./ru.md) | `coverage-corpus-ru.txt` | 503 | 496 | 1 | 0 | **99.4%** | 3 | 2 | 1 |
| [`fr`](./fr.md) | `coverage-corpus-fr.txt` | 503 | 497 | 0 | 0 | **99.4%** | 3 | 1 | 0 |
| [`uk`](./uk.md) | `coverage-corpus-uk.txt` | 505 | 492 | 5 | 0 | **99.4%** | 3 | 1 | 0 |
| [`fi`](./fi.md) | `coverage-corpus-fi.txt` | 503 | 497 | 0 | 0 | **99.4%** | 3 | 0 | 1 |
| [`es`](./es.md) | `coverage-corpus-es.txt` | 502 | 498 | 0 | 0 | **99.6%** | 2 | 1 | 0 |
| [`it`](./it.md) | `coverage-corpus-it.txt` | 502 | 498 | 0 | 0 | **99.6%** | 2 | 0 | 0 |
| [`el`](./el.md) | `coverage-corpus-el.txt` | 507 | 493 | 5 | 1 | **99.8%** | 1 | 1 | 0 |
| [`la`](./la.md) | `coverage-corpus-la.txt` | 501 | 498 | 1 | 0 | **99.8%** | 1 | 0 | 1 |
| [`nl`](./nl.md) | `coverage-corpus-nl.txt` | 501 | 498 | 1 | 0 | **99.8%** | 1 | 0 | 0 |
| [`sv`](./sv.md) | `coverage-corpus-sv.txt` | 501 | 499 | 0 | 0 | **99.8%** | 1 | 0 | 0 |
| [`af`](./af.md) | `languages/af/content/starter/wordlist.json` | 500 | 500 | 0 | 0 | **100.0%** | 0 | 0 | 0 |
| [`en`](./en.md) | `coverage-corpus-en.txt` | 500 | 500 | 0 | 0 | **100.0%** | 0 | 0 | 0 |
| [`hbo`](./hbo.md) | `entries.rank (Westminster Leningrad Codex)` | 500 | 500 | 0 | 0 | **100.0%** | 0 | 0 | 0 |
| [`grc`](./grc.md) | `coverage-corpus-grc.txt` | 568 | 367 | 133 | 0 | **100.0%** | 0 | 0 | 0 |

---

## Cross-Language Systemic Patterns

1. **Unranked `entries.rank` (`27 / 30` DBs) & Unranked `senses.sort_order` (`30 / 30` DBs):**
   - Only `hbo` (`6,223` ranked), `grc` (`5,049`), and `af` (`1,944`) populate `entries.rank`, leaving **27 DBs** with `ranked_entries = 0`. Because `dictionary-db.ts` selects inflections via `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1` and `build-dictionary.ts` preserves raw Wiktionary alphabetical POS/etymology order:
     - `[character]` letter names hijack high-frequency function words (`es` `de/y/a/o`, `fr` `a/à`, `pt` `a/o/e`, `it` `e/a/è/i/o`, `en` `a/i`, `cs`/`ru`/`uk`/`pl`/`hu`).
     - Title-case/ALL-CAPS `[name]` entries collide under case-folding (`en` `me` -> Maine, `go` -> Gorontalo, `am` -> Amazonas, `water` -> Devon hamlet; `de` `am`/`im`/`man`; `pt` `como`/`se`/`no`/`si`; `tr` `adam`/`nisan`).
     - Obscure base lemmas hijack high-frequency inflections on `rowid` order (`en` `is->i`, `had->got`, `did->de`, `came->cum`; `es` `es->e`, `ha/han/he->her`; `ar` `التي->الة`, `يكون->كون`; `de` `sie->Siegen`, `er->er-`).
     - Even `grc` (where `entries.rank` eliminates broken links) still suffers `44` `S0` intra-entry ordering defects, and `zh` (`dict-zh-2026-11-13b`) omits `zh_sense_ranked` and leaves `55` Classical/paleographic `S0` glosses ahead of modern Mandarin.
2. **Non-Lexical Wiktionary `[syllable]` Headers in Japanese (`ja`):**
   - `build-dictionary.ts` omits `"syllable"` from `skipPos` (only `"romanization"` is stripped), allowing `[syllable]` gojūon-order entries to take `S0` and `pos` on **44 of the top 500** Japanese entries (`の`, `に`, `て`, `は`, `が`, `た`, `を`, `で`, `し`, etc.).
3. **Wiktionary Pronoun-Navbox & Conjugation-Table Cross-Contamination:**
   - Multi-lemma pronoun summary templates emit cross-lemma `inflections` rows where one anchor lemma sits at the lowest `rowid`: `sv` (`{{sv-pronouns}}` routes 17 oblique pronouns to `de`), `uk` (`{{uk-personal pronouns}}` routes 19 pronouns to `я`), `fi` (`me`/`te`/`he`/`ne`/`mi`), `el` (`η`/`τα` paradigm leaks), and `tr` (`ben`/`sen` -> `biz`/`siz`).
4. **Split English-Wiktionary Subpages (`i/languages a to l` vs `i/languages m to z`):**
   - Single-letter entry `i` drops core prepositions/articles in `it` (`#014 i` plural article lost to `a to l`), `sv` (`#005 i` `"in"` lost to `m to z`), and `nb` (`#001 i` `"in"` lost to `m to z`).
5. **Abjad / Clitic / Stress-Mark Key Folding (`ar`, `he`, `hbo`, `it`):**
   - Stripping vowel diacritics merges proclitic + noun/particle strings with unrelated unpointed roots in `ar` and `he`, while `hbo` ranks bare unprefixed WLC forms (`ownWeight`) over total lemma frequency and leaves `U+034F` (`ירושל͏ם`) unstripped. In `it`, **76.7% of `inflections` rows** retain editorial stress marks (`sìa`), stranding unaccented `sia` on `sio`.
6. **Benign `{{etymon}}` `U+2060` Wrappers vs Genuine Markup/Homoglyph Leaks:**
   - Direct field-level scanning proved that nearly all `\p{Cf}` (`U+2060` WORD JOINER / `U+202C`) hits sit inside `entries.etymology` around Wiktionary Lua `/.../` slash formatting (`23` top-500 entries in `tr`, `14` in `ar`, `11` in `grc`). Genuine top-500 encoding/markup corruptions are rare (`6` total entries across `hbo`, `uk`, `pl`, `ja`, `grc`), though DB-wide mixed-script Cyrillic/Greek lookalike keys affect `el` (`297`), `ru` (`473`), and `uk` (`121`) outside the top 500.

---

## Full-DB Structural & Encoding Health (All 30 Databases)

Across all 30 SQLite files (**7,029,404** entries, **9,503,578** senses, **21,456,780** inflections): **zero** `empty_gloss_senses` (0), **zero** `null_pos_senses` (0), and **zero** `orphaned_inflections` (0) fleet-wide, and **zero** `zero_sense_entries` / `inflections_to_zero_sense_entry` in 29 of 30 DBs (sole exception: `af` with **3** zero-sense entries—`kokkedoor`, `onkreukbaar`, `sorgeloos`—targeted by **4** inflection rows). DB-wide `self_loop_inflections` total **1,426** (all secondary `alternative`/`obsolete` rows except where noted in individual language reviews).

| Lang | Size (MB) | Entries | Senses | Inflections | Ranked Entries | Self-Loops | `error-unrec` Infl | Full-DB Encoding / Markup / Script Signals | Junk Heuristic Hits (script / punct / stub / boilerplate) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [`eo`](./eo.md) | 41.2 | 134,553 | 137,486 | 227,023 | 0 | 0 | 0 | etym-Cf=6 | 77 / 2 / 0 / 19 |
| [`cs`](./cs.md) | 55.4 | 68,780 | 88,939 | 442,574 | 0 | 0 | 12 | etym-Cf=9 | 204 / 0 / 0 / 5 |
| [`id`](./id.md) | 12.4 | 34,999 | 59,570 | 29,637 | 0 | 0 | 914 | etym-Cf=23 | 230 / 2 / 1 / 5 |
| [`af`](./af.md) | 2.0 | 10,220 | 12,049 | 7,419 | 1,944 | 0 | 0 | Clean (0) | 184 / 0 / 26 / 1 |
| [`hu`](./hu.md) | 244.1 | 72,565 | 90,875 | 1,978,780 | 0 | 0 | 724,185 | etym-Cf=49, etym-mk=1, infl-mk=17 | 243 / 4 / 0 / 3 |
| [`la`](./la.md) | 264.6 | 834,545 | 1,091,598 | 970,120 | 0 | 0 | 1 | etym-Cf=87, gloss-mk=3, etym-mk=2 | 329 / 53 / 2 / 8 |
| [`pt`](./pt.md) | 115.4 | 424,120 | 579,848 | 415,280 | 0 | 0 | 0 | etym-Cf=45, ipa-mk=1 | 519 / 20 / 0 / 16 |
| [`nl`](./nl.md) | 43.8 | 137,749 | 209,821 | 169,658 | 0 | 0 | 924 | etym-Cf=5, gloss-mk=1 | 576 / 13 / 0 / 11 |
| [`fr`](./fr.md) | 100.3 | 387,408 | 492,244 | 377,068 | 0 | 0 | 0 | etym-Cf=14 | 536 / 142 / 21 / 17 |
| [`en`](./en.md) | 333.5 | 1,360,417 | 1,801,855 | 509,211 | 0 | 0 | 1 | etym-Cf=234, gloss-Cf=2, infl-Cf=2, gloss-mk=80, etym-mk=10, pua/idc=3 | 10,270 / 702 / 20 / 50 |
| [`hi`](./hi.md) | 23.0 | 36,098 | 64,468 | 83,031 | 0 | 0 | 80 | etym-Cf=184, gloss-mk=2 | 16 / 4 / 2 / 1 |
| [`bn`](./bn.md) | 9.3 | 10,099 | 16,059 | 40,039 | 0 | 0 | 5 | etym-Cf=69, gloss-Cf=4 | 6 / 1 / 0 / 1 |
| [`pl`](./pl.md) | 168.2 | 173,464 | 275,486 | 1,150,172 | 0 | 0 | 78,555 | etym-Cf=77, gloss-Cf=3, infl-Cf=3, gloss-mk=10, etym-mk=1 | 473 / 4 / 0 / 8 |
| [`hbo`](./hbo.md) | 8.4 | 6,248 | 9,761 | 45,026 | 6,223 | 0 | 1,619 | Clean (0) | 1 / 0 / 2 / 0 |
| [`tr`](./tr.md) | 285.4 | 41,505 | 61,626 | 2,322,472 | 0 | 0 | 85,432 | etym-Cf=238 | 78 / 19 / 0 / 3 |
| [`ru`](./ru.md) | 244.8 | 427,455 | 508,518 | 1,000,100 | 0 | 62 | 165 | etym-Cf=23, infl-Cf=2, mixed=473 | 574 / 13 / 6 / 10 |
| [`de`](./de.md) | 147.1 | 344,769 | 731,024 | 586,599 | 0 | 0 | 147 | etym-Cf=10, infl-Cf=14, gloss-mk=1, etym-mk=1 | 1,714 / 78 / 30 / 10 |
| [`grc`](./grc.md) | 294.4 | 66,059 | 96,289 | 1,946,607 | 5,049 | 26 | 12 | etym-Cf=284, word-Cf=1, infl-Cf=10, gloss-mk=3, mixed=167 | 87 / 17 / 2 / 4 |
| [`nb`](./nb.md) | 19.9 | 76,215 | 96,075 | 86,463 | 0 | 0 | 24 | etym-Cf=4, infl-Cf=1 | 157 / 2 / 0 / 4 |
| [`el`](./el.md) | 105.3 | 81,208 | 113,215 | 568,405 | 0 | 114 | 347 | etym-Cf=6, gloss-mk=1, infl-mk=2, mixed=297 | 274 / 35 / 1 / 30 |
| [`fi`](./fi.md) | 524.6 | 251,209 | 317,413 | 4,451,911 | 0 | 0 | 65 | etym-Cf=9, gloss-Cf=3, gloss-mk=1, etym-mk=2 | 751 / 11 / 1 / 10 |
| [`uk`](./uk.md) | 69.7 | 55,652 | 85,271 | 355,623 | 0 | 0 | 9 | etym-Cf=145, mixed=121 | 99 / 4 / 1 / 3 |
| [`it`](./it.md) | 157.9 | 585,745 | 769,192 | 633,335 | 0 | 0 | 30 | etym-Cf=17 | 405 / 16 / 0 / 24 |
| [`es`](./es.md) | 274.4 | 773,494 | 912,883 | 1,157,334 | 0 | 0 | 277 | etym-Cf=53, etym-mk=1 | 629 / 23 / 0 / 17 |
| [`he`](./he.md) | 23.6 | 14,379 | 23,929 | 120,810 | 0 | 0 | 2,460 | etym-Cf=99, infl-Cf=8, gloss-mk=3 | 22 / 27 / 0 / 3 |
| [`zh`](./zh.md) | 62.1 | 147,050 | 222,718 | 113,779 | 0 | 0 | 360 | etym-Cf=36, infl-Cf=1, gloss-mk=7, etym-mk=1, pua/idc=41 | 3,506 / 136 / 13 / 22 |
| [`ko`](./ko.md) | 49.4 | 51,632 | 67,509 | 359,407 | 0 | 0 | 60 | etym-Cf=12, gloss-mk=1, etym-mk=1, pua/idc=7 | 322 / 105 / 0 / 58 |
| [`sv`](./sv.md) | 75.8 | 303,289 | 360,140 | 309,319 | 0 | 0 | 394 | etym-Cf=10, etym-mk=3 | 874 / 19 / 2 / 35 |
| [`ar`](./ar.md) | 83.8 | 26,521 | 60,714 | 375,509 | 0 | 1,224 | 788 | etym-Cf=371, gloss-Cf=1, gloss-mk=1, mixed=4 | 128 / 9 / 0 / 5 |
| [`ja`](./ja.md) | 80.3 | 91,957 | 147,003 | 624,069 | 0 | 0 | 2,504 | etym-Cf=13, gloss-Cf=3, gloss-mk=4, etym-mk=7, pua/idc=6 | 737 / 246 / 32 / 24 |

---

## Prioritized Fleet-Wide Recommendations

1. **Populate `entries.rank` and Rank `senses` at Dictionary Build Time (`27`–`30` DBs):** Feed each language's coverage/frequency corpus into `build-dictionary.ts` so `entries.rank` is populated (`ORDER BY e.rank` resolves unranked inflection tie-breaks across `de`, `uk`, `ru`, `ar`, `nl`, `pl`, `es`, `it`, `he`, `sv`) and reorder `senses.sort_order` to place core modern lexical POS (`noun`, `verb`, `adj`, `adv`, `prep`, `conj`, `pron`, `det`, `particle`) ahead of `character`, `name`, `suffix`/`prefix`, and `abbreviation`.
2. **Fix Language-Specific Build Extraction Bugs (Highest Defect-Reduction Leverage):**
   - **`ja`:** Add `"syllable"` (alongside `"romanization"`) to `skipPos` or demote `[syllable]` below all lexical POS (`-44` top-500 defects immediately).
   - **`sv`, `uk`, `fi`, `el`, `tr`:** Strip cross-lemma pronoun/determiner navbox rows (`{{sv-pronouns}}`, `{{uk-personal pronouns}}`, `el` `η`/`τα`) from `inflections` (`-17` defects in `sv`, `-19` in `uk`, majority of `el` `34` links).
   - **`it`, `sv`, `nb`:** Repair Wiktionary split-subpage `i/languages a to l` / `i/languages m to z` extraction for `#014 i` (`it`), `#005 i` (`sv`), and `#001 i` (`nb`); strip editorial stress accents into `it` inflection keys (`76.7%` of `inflections` rows).
   - **`zh`:** Restore/enable `zh_sense_ranked` sorting in `dict-zh` and suppress mismatched secondary polyphone IPAs.
   - **`hbo` & `ar` / `he`:** Sort `hbo` `S0` by total WLC `lemma.count` (not `ownWeight`) and strip `U+034F` (`ירושל͏ם`) in `foldHbo`; prioritize common vocalized/uncliticized headwords in `ar`/`he`.
3. **Filter Unusable `inflections` & `error-unrecognized-form` Noise (`de`, `pl`, `he`, `ko`, `ar`):** Suppress spurious `alternative`/combining-form/eumhun-character inflections and non-target script lookalikes (`ru` `473`, `el` `297`, `uk` `121`), and resolve broken `form-of` target annotations (`he` `\ שְׁנַיִם` / trailing ` m`, `uk` `impf`/`pf` suffixes).
4. **Sanitize Unexpanded Markup & Strip `\p{Cf}` Control Characters at Build Time:** Strip `{{syn of|...}}` / `Template:` / `[[` / HTML fragments in `senses.gloss` (including `ja` `#193 どこ`, `pl` `#182 stanie` / `#299 prawda`, `grc` `#066 τε`), strip `U+2060`/`U+202C`/`U+00AD` across `etymology` and `gloss` fields, and verify NFC key normalization (`hbo` `U+034F`, `uk` `ₚосія`).
5. **Expand Sparse Lexicons (`bn`, `ar`) & Document Runtime Clitic Coverage (`ko`, `he`, `ja`):** Prioritize `bn` (`10,099` entries, `90.8%` raw cov) and `ar` (`93.6%`) missing high-frequency lemmas, while ensuring `ReaderApp` tokenization/morphology continues covering agglutinative eojeols (`ko` `67.8%` raw DB cov) and proclitics (`he` `87.4%`).

---

## Methodology & 5-Category Defect Rubric

- **Sampling:** Read-only extraction mirrored `ReaderApp` key folding (`foldWord` + `stripFromKeys` + `el` final-sigma fix + `en`/`it` corpus header skip) across the first `500` distinct resolved entries per language from `ReaderApp/scripts/coverage-corpus-<lang>.txt` (or WLC/`top_words` where corpus lists differed or did not exist).
- **Verification:** Each of the 15,000 sampled entries was inspected programmatically and manually (including direct SQLite queries on multi-sense entries, IPA/etymology codepoints, and `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1` inflection resolution) and cross-validated with Wilson 95% confidence intervals.
- **Calibrated 5-category rubric:**
  1. `wrong_or_missing_first_sense` — `S0` gloss fails to represent the dominant everyday meaning of the word (letter-name `[character]`, proper-name, archaic/dialectal/obscure homograph, or bare unglossed header). Standard living polysemy is not penalized.
  2. `wrong_pos` — Non-lexical or proper-noun `S0.pos` (`character`, `name`, `symbol`, `affix`/`suffix`) hijacks a standalone word, or `S0.pos` contradicts the gloss (`la` `sapiens` `verb`, `tr` `başına` `verb`, `af` `idee` `adv`).
  3. `broken_lemma_or_inflection_link` — Missing target entry (`ORPHAN_INFL` / unresolved `form-of`), zero-sense target, or wrong lemma winning the `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1` inflection query.
  4. `junk_entry` — Entry lacks any substantive lexical content (e.g., pure non-defining circular boilerplate, bogus geographical stub `ভোট -> Bhutan`).
  5. `encoding_problem` — Corrupted UTF-8 (`U+FFFD`), mojibake, mixed-script homoglyph corruption (`uk` `ₚосія`), non-stripped invisible formatters breaking key matching (`hbo` `U+034F` in `ירושל͏ם`), or raw unexpanded wiki/template markup in visible user fields (`grc` `τε`, `ja` `どこ`, `pl` `stanie`/`prawda`). Intentional Unicode notation (`zh` IDC, `la` macron+breve) and benign Wiktionary `{{etymon}}` `U+2060`/`U+202C` Lua slash wrappers inside `entries.etymology` are reported in Full-DB Structural Health rather than counted as sample entry defects.
