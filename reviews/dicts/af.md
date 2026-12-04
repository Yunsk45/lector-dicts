# Afrikaans (`af`) Dictionary Quality Audit

- **Language:** Afrikaans (`af`)
- **Release tag:** `dict-af-2026-11-25b`
- **SHA-256:** `434c62ba11e480332ae5cb3de8d341f8e3437d92553987ccf9426538794f89f7`
- **File size:** `2.00 MB` (`2,097,152` bytes)
- **Source:** Wiktionary (English edition), extracted by `wiktextract` / `kaikki.org` (`kaikki.org-dictionary-Afrikaans.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0), merged with curated entries/inflections and `dictionary-roots.json` frequency ranks
- **Database scale:** `10,220` entries · `12,049` senses · `7,419` inflections · `1,284` related forms · `1,944` ranked entries
- **Sample evaluated:** `500` most frequent entries from `languages/af/content/starter/wordlist.json` (ranks `R1`–`R500`, `100.0%` exact matches)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **18 / 500** | Distinct sampled entries with ≥1 defect |
| **Defect rate** | **3.60%** (`3.6%`) | 95% Wilson CI: **[2.29%, 5.62%]** |
| `wrong_or_missing_first_sense` | **17 / 500** (`3.40%`) | Homograph hijacks (`was`, `as`, `maar`, `oor`, `meer`, `deur`, `ou`, `wag`, `ken`, `tog`, `hoop`, `lyk`, `ry`, `ag`, `das`) and missing dominant senses (`kies`, `pas`) |
| `wrong_pos` | **1 / 500** (`0.20%`) | Upstream Wiktionary POS error tagging noun `idee` ("idea") as `adv` |
| `broken_lemma_or_inflection_link` | **0 / 500** (`0.00%`) | Zero orphan links, zero broken form-of chains, all 41 inflected top-500 forms resolve to true lemmas |
| `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word artifacts, placeholders, foreign leaks, or garbage IPAs |
| `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray invisibles, or non-NFC strings |
| **Top-500 raw coverage** | **100.0%** (`500 / 500`) | `500` exact hits, `0` inflection-only hits, `0` unresolved tokens |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `die` through `#500` `onmoontlik`) of `/tmp/lector-dict-audit/bundles/af-top500.txt`, drawn from `languages/af/content/starter/wordlist.json` (`1,000` lemmas). Every token `#001`–`#500` resolved via `EXACT` match in `entries` (`cutoff_rank = 500`).
- **Direct DB inspection:** Every multi-sense, multi-POS, inflection-linked, curated, or suspicious entry—plus encoding, POS consistency, and all outgoing `inflections` rows—was verified directly via read-only `sqlite3` / `bun:sqlite` queries on `/tmp/lector-dict-audit/dbs/dictionary-af.db`.
- **Automated flag calibration (`FLAGS` used as hints only):**
  - `FORM_OF_MISSING_TARGET` fired on **2 entries** (`#140 dis` → `"contraction of dit + is (this's, that's, it's)"` and `#328 moenie` → `"contraction of moet + nie, literally “mustn’t; shouldn’t”"`). Both constituent morphemes (`dit`, `is`, `moet`, `nie`) exist in `entries` with full senses (`R10`, `R2`, `R46`, `R4`), so both are valid contraction glosses and **not** broken links.
  - Conversely, manual review plus SQLite inspection identified **17 `wrong_or_missing_first_sense` defects** and **1 `wrong_pos` defect** (`#473 idee`), none of which carried automated `FLAGS`.
- **Nuanced non-defects documented rather than penalized:**
  - **Valid close polysemy & cross-POS overlap:** Core function words whose `S0` already provides the dominant translation under an adjacent POS (`#008 in` `[adv] in; inside; within` before `[prep]`, `#012 te` `[adv] indicating excess: too` before `[prep] to`, `#021 op` `[adv] on` before `[prep]`, `#030 aan` `[adv] on` before `[prep]`, `#070 tot` `[conj] until` before `[prep]`, `#096 onder` `[adv] under` before `[prep]`) and genuine close polysemes (`#013 sy` `[pron] she` before `[det] his`/`its`, `#056 al` `already`/`all`, `#102 weg` `way; path`/`away`, `#208 lig` `light`, `#229 môre` `tomorrow`/`morning`, `#244 stem` `vote`/`voice`, `#288 gebou` `building`, `#339 party` `party`/`some`, `#350 vlieg` `fly`/`to fly`, `#476 ouer` `parent`/`older`) were **not** counted as defects.
  - **Curated full-word POS labels & multi-meaning slash glosses:** Entries merged from `dictionary-roots.json` use full-word POS labels (`preposition`, `adverb`, `adjective`, `conjunction`, `pronoun`, `determiner`) that are valid readable tags matching their glosses (see POS consistency note in Structural Health). Two curated entries pack a secondary POS into a slash gloss while keeping the dominant meaning and POS first (`#074 weer`: `[adverb] again/weather`; `#253 keer`: `[noun] time/turn/prevent`); they are noted in Structural Health rather than counted as `wrong_pos`.

---

## Findings by Category

### 1. `wrong_or_missing_first_sense` — `17` issues found

Seventeen entries fail at `sort_order = 0`. Because `sensesRanked = false` (`senses.sort_order` preserves Kaikki English Wiktionary etymology and alphabetical POS order), rare or minor noun homographs systematically precede core Afrikaans verbs, conjunctions, prepositions, adverbs, and adjectives (`was`, `as`, `maar`, `oor`, `meer`, `deur`, `ou`, `wag`, `ken`, `tog`, `hoop`, `lyk`, `ry`, `ag`, `das`), and two entries completely omit their dominant modern senses (`kies` missing `"to choose"`, `pas` missing `"just now"` / `"to fit"`).

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#020` | `20` | `was` | `[noun] wax` (`S1 [verb] past of wees`, `S2 to wash`) | `[verb] past of wees` ("was / were") |
| `#023` | `23` | `as` | `[noun] ash` (`S1` ashes, `S2` axle, `S3` axis; `[conj] if`/`when` at `S4`–`S5`) | `[conj] if; when; than; as` |
| `#025` | `25` | `maar` | `[adv] only; solely; just` (`S1`–`S6` modal particle senses; `[conj] but; however` buried at `S7`) | `[conj] but; however` |
| `#053` | `53` | `oor` | `[noun] ear` (`[prep] over, above`, `about, concerning` at `S1`–`S5`) | `[prep] over, above; about, concerning; across` |
| `#060` | `60` | `meer` | `[noun] lake` (`[det] more` at `S1`) | `[det]` / `[adv] more` |
| `#068` | `68` | `deur` | `[noun] door` (`[prep] through`, `by` at `S1`–`S3`) | `[prep] through; by (indicating an agent)` |
| `#131` | `131` | `ou` | `[noun] an old fellow, guy, bloke` (`[adj] attributive form of oud` at `S1`) | `[adj] attributive form of oud` ("old") |
| `#176` | `176` | `wag` | `[noun] guard` (`[verb] to wait` at `S1`) | `[verb] to wait` |
| `#182` | `182` | `ken` | `[noun] chin` (`[verb] To know (a person, a thing), be acquainted with` at `S1`) | `[verb] to know (a person, place, or thing)` |
| `#225` | `225` | `tog` | `[noun] expedition, journey` (`[adv] still, notwithstanding, yet, surely` at `S1`) | `[adv] yet, still, surely, after all` |
| `#235` | `235` | `hoop` | `[noun] heap` (`[noun] hope` at `S1`, `[verb] to hope` at `S2`) | `[noun] hope` / `[verb] to hope` |
| `#275` | `275` | `lyk` | `[noun] dead body; corpse` (`[verb] to look, to appear` at `S1`) | `[verb] to look, to appear, to seem` |
| `#366` | `366` | `ry` | `[noun] row` (`[verb] to ride` at `S1`, `[verb] to drive` at `S2`) | `[verb] to ride; to drive` |
| `#420` | `420` | `ag` | `[noun] esteem` (`S1` eight, `S2`–`S3` regard/heed; `[intj] oh, oh no...` buried at `S4`) | `[intj] oh, ah, oh no, oh dear` (or `[num] eight`) |
| `#448` | `448` | `kies` | `[noun] cheek` (sole sense; `"to choose"` is completely absent) | `[verb] to choose, to select, to elect` |
| `#459` | `459` | `pas` | `[noun] pace, step` (`S1 [noun] pass`; `"just now"` and `"to fit"` are completely absent) | `[adv] just, just now, recently` / `[verb] to fit, suit` |
| `#465` | `465` | `das` | `[noun] badger` (`S1` hyrax; `[noun] tie, necktie` buried at `S2`) | `[noun] tie, necktie` |

*(Note: Why `kies` lacks `"to choose"` — `dictionary-roots.json` defines `kies` at rank `385` as `verb: "choose"`, and `expand-dictionary`/`build-dictionary` only inserts fallback curated senses when `entries` lacks a key. Because Kaikki Wiktionary already had `kies` with the minor/dialectal noun sense `"cheek"` — whereas standard Afrikaans for "cheek" is `wang` and noun `kies` is "molar tooth" — the curated `"choose"` sense was skipped.)*

---

### 2. `wrong_pos` — `1` issue found

One entry has a factually incorrect `S0.pos` tag directly contradicting `S0.gloss`. All `500` sampled entries have non-null, non-empty POS tags, and zero top-500 entries suffer from non-lexical `character` or `name` hijacks at `S0`.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#473` | `473` | `idee` | `[adv] idea` (sole sense, from Kaikki Wiktionary) | `noun` |

*(Per rubric, valid lexical POS tags matching a hijacking homograph sense—e.g. `noun` on `was -> wax`, `as -> ash`, `oor -> ear`, `meer -> lake`, `deur -> door`, `ken -> chin`, `kies -> cheek`, or `adv` on `maar -> only`—are counted under Category 1 only, not `wrong_pos`. Note also curated slash-gloss POS conflations `#074 weer` `[adverb] again/weather` and `#253 keer` `[noun] time/turn/prevent`, plus missing secondary verb sense on `#316 reis` `[noun] journey, trip, voyage` and missing adj/adv sense on `#463 totaal` `[noun] total`.)*

---

### 3. `broken_lemma_or_inflection_link` — `0` issues found

`0 issues found` in the `500` sampled entries. Zero sampled entries have orphaned `inflections` rows, zero point to 0-sense lemmas, and all `41` inflected surface forms in the top 500 resolve cleanly to their true lemmas (including multi-candidate `#097 nuwe` → `nuut` at `rank = 464` ahead of obsolete `nuwt` at `rank = null`, and `#145 laaste` / `#341 later` → `laat`, which holds `[adj] late` at `S5`).

*(Non-blocking `inflections` noise observed on exact-matched base lemmas: `#038 word` carries an incoming `present` link to obsolete `worde` (`"obsolete form of word"`, forming a two-node variant pair where `word` retains full definitions), `#046 moet` carries a dialectal `alternative` link to `met` (`"with"`), `#120 eers` links to `eer` (`plural` of `"honour"`), `#326 slegs` links to `sleg` (`partitive` `"bad"`), and `#373 koning` links to `koningin` (`masculine`). Because `exact` headword lookup wins on all five tokens, none break user lookups.)*

---

### 4. `junk_entry` — `0` issues found

`0 issues found` in the `500` sampled entries. Every sampled token is a valid Afrikaans word, contraction (`#140 dis`, `#328 moenie`), or letter/pronoun (`#122 u`), with zero placeholders, foreign-section leaks, or garbage IPA strings.

---

### 5. `encoding_problem` — `0` issues found

`0 issues found` in the `500` sampled entries. All `500` sampled entries, senses, inflections, related forms, IPAs, and etymologies are clean NFC UTF-8 with zero `U+FFFD`, mojibake, raw wiki markup, HTML entities, or stray control/invisible characters.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `languages/af/content/starter/wordlist.json` (`1,000` lemmas; `500` evaluated from `R1` to `R500`).
- **Raw top-500 coverage:** **100.0%** (`500 / 500` resolved, **0 unresolved**).
- **Resolution breakdown:** `500` `EXACT` headword hits, `0` `INFL` hits, `0` fallback hits (`raw_unresolved = 0`, `genuine_missing_estimate = 0`, `agglutinative_or_clitic_estimate = 0`).
- **IPA coverage in sample:** `331 / 500` (`66.2%`) entries carry IPA (`169` entries lack IPA, mostly curated entries filled from `dictionary-roots.json` or Kaikki inflected forms without pronunciation templates).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false`. Unlike larger Kaikki-only DBs, `1,944 / 10,220` (`19.0%`) entries carry non-null `entries.rank` (`453 / 500` = `90.6%` in the top-500 sample), though `senses.sort_order` remains unranked.
- **Relational integrity:**
  - `0` empty glosses, `0` null POS rows, `0` orphaned `inflections`, and `0` self-loop inflections.
  - **`3` zero-sense entries** exist outside the top 500: `kokkedoor`, `onkreukbaar`, and `sorgeloos`.
  - **`4` `inflections_to_zero_sense_entry` rows** point to those zero-sense entries (`onkreukbaare`, `onkreukbaarder`, `onkreukbaarste` → `onkreukbaar`; `kokkedore` → `kokkedoor`).
- **Inflection & related-form extraction anomalies:**
  - `0` `table-tags`/`inflection-template` rows and `0` bare `form` rows, but **`14` `error-unknown-tag` rows** (`gestole`, `dure`, `sterke`, `gesproke`, `vuile`, `rooie`, `gryse`, `sware`, `gestorwe`, `nabyer|naaste`, `nabyste`, `groue`, `varse`, `swakke`), including **`nabyer|naaste` → `naby`** (`rowid=2954`), where an unsplit pipe `|` breaks lookup of `nabyer` / `naaste`.
  - **`16` `related_forms` rows** contain leaked Wiktionary footnote digits: `jul1` (`8` rows) and `hul1` (`8` rows) across pronoun paradigms (`my`, `sy`, `u`, `ons`, `dit`, `jou`, `hy`, `hom`).
- **POS tag naming split:** Merging `kaikki` Wiktionary tags with `dictionary-roots.json` produces split POS naming in `senses`: `adj` (`1,401`) vs `adjective` (`155`), `adv` (`258`) vs `adverb` (`21`), `prep` (`65`) vs `preposition` (`9`), `conj` (`31`) vs `conjunction` (`7`), `pron` (`71`) vs `pronoun` (`2`), `det` (`41`) vs `determiner` (`2`), `intj` (`41`) vs `interjection` (`4`), and `num` (`136`) vs `number` (`1`).
- **Full-DB encoding & junk scan:**
  - `encoding_issues: {}` — **0** `U+FFFD`, HTML/wiki leaks, non-NFC keys, or invisible format characters across all `10,220` entries, `12,049` senses, `7,419` inflections, and `1,284` related forms.
  - `184` `entries.non_target_script` flags from `af-stats.json` (reflecting `132` ordinal/Bible-book entries with digits such as `1e`, `1ste`, `1 konings`, plus `40` abbreviated/punctuated entries such as `jan.`, `feb.`, `bv.`, `a.g.v.`, and `as die duiwel oud word, gaan hy onder die preekstoel sit`), `26` `senses.stub_lt2` (all valid single-letter alphabet names `a: "A"`–`z: "Z"` or short prepositions/conjunctions like `of`, `in`, `at`), and `1` `senses.boilerplate` regex false hit (`sien jou later: "see you later"`).

---

## Actionable Recommendations

1. **Rank `senses` at build time for `af` homograph collisions:** Use `entries.rank` / curated primary POS hints from `dictionary-roots.json` (and demote `noun` homographs when a top-500 `verb`, `conj`, `prep`, `adv`, `det`, `adj`, or `intj` sense exists on the same headword) to fix `was`, `as`, `maar`, `oor`, `meer`, `deur`, `ou`, `wag`, `ken`, `tog`, `hoop`, `lyk`, `ry`, `ag`, and `das`.
2. **Merge curated senses into existing Kaikki headwords with missing primary meanings & fix `idee`:**
   - Allow `scripts/curated-entries/af.json` (or `dictionary-roots.json` overrides) to prepend or merge missing dominant senses even when Kaikki already has an entry—specifically adding `[verb] to choose, to select, to elect` to `kies`, `[adv] just, just now` / `[verb] to fit, suit` to `pas`, `[verb] to travel` to `reis`, and `[adj]/[adv] total, totally` to `totaal`.
   - Override Kaikki's `idee` POS from `adv` to `noun` in `scripts/curated-entries/af.json` (with an override flag) and split `#074 weer` (`[adv] again` + `[noun] weather`) and `#253 keer` (`[noun] time, turn` + `[verb] to prevent, stop`).
3. **Eliminate the 3 zero-sense entries and clean inflection/related-form extraction artifacts:**
   - Either add glosses for `kokkedoor`, `onkreukbaar`, and `sorgeloos` or drop them along with their `4` dangling `inflections` rows (`onkreukbaare`, `onkreukbaarder`, `onkreukbaarste`, `kokkedore`).
   - Split pipe-joined `inflected_form` values such as `nabyer|naaste` → `naby` into separate rows, and strip trailing Wiktionary footnote digits (`jul1` → `jul`, `hul1` → `hul`) in `related_forms`.
4. **Normalize POS tags & improve IPA coverage:** Map full-word curated POS labels (`adjective`, `adverb`, `preposition`, `conjunction`, `pronoun`, `determiner`, `interjection`, `number`) to the canonical Wiktionary short forms (`adj`, `adv`, `prep`, `conj`, `pron`, `det`, `intj`, `num`) during `build-dictionary.ts`, and backfill IPA for the `169` top-500 entries currently lacking pronunciation.
