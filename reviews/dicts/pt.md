# Portuguese (`pt`) Dictionary Quality Audit

- **Release tag:** `dict-pt-2026-11-13`
- **SHA-256:** `4670016b3d2bf3eee76f85899bace7ba1cc08aac553902035929e8589f477378`
- **SQLite DB size:** 115.43 MB (`424,120` entries, `579,848` senses, `415,280` inflections, `28,019` related forms)
- **Source:** Wiktionary (English edition) via kaikki.org (`kaikki.org-dictionary-Portuguese.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Audit date:** 2026-12-04
- **Audit verdict:** **Good structural integrity, moderate sense-ordering defects (4.40%)** — 99.2% exact top-500 coverage with zero broken links, junk entries, or encoding errors in the 500-entry sample, but 22 high-frequency entries (including top-5 words `a`, `o`, `e` and top-25 `no`, `se`, `como`) suffer from Wiktionary homograph hijacks at `S0`.

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Sample size** | `500` | Distinct dictionary entries sampled from `scripts/coverage-corpus-pt.txt` (cutoff rank 504) |
| **Unique defective entries** | `22 / 500` | Every defect arises from sense ordering (`S0` hijack or bare self-referential cross-ref) |
| **Sample error rate** | `4.40%` (`4.4%`) | Exact proportion `22 / 500` |
| **95% Wilson CI** | `[2.92%, 6.57%]` | Two-sided Wilson score interval (`z = 1.96`, `n = 500`) |
| **1. `wrong_or_missing_first_sense`** | `22 / 500` | Letter names, abbreviations, proper nouns, or minor homographs ahead of dominant modern meaning |
| **2. `wrong_pos`** | `6 / 500` | Non-lexical/proper-name `S0.pos` (`character`, `name`) hijacking common words (`a`, `o`, `e`, `se`, `como`, `si`) |
| **3. `broken_lemma_or_inflection_link`** | `0 / 500` | 0 orphans, 0 broken form-of chains (non-sample `inflections` noise noted in structural health) |
| **4. `junk_entry`** | `0 / 500` | 0 non-word artifacts, placeholders, or foreign-section leaks in sample |
| **5. `encoding_problem`** | `0 / 500` | 0 mojibake, raw markup, control characters, or non-NFC keys in sample |
| **Top-500 raw coverage** | `496 / 500` (`99.2%`) | All 496 hits resolved via `EXACT`; all 4 misses are English/brand corpus noise |

---

## Methodology & Sampling Notes

- **Sampling:** All 500 entries (`#001`–`#500`) were drawn sequentially by exact lookup against `scripts/coverage-corpus-pt.txt` (4,976 tokens, Brazilian-Portuguese-leaning web/subtitle frequency list), skipping the 4 unresolved English/brand tokens (`the` at R93, `of` at R168, `and` at R296, `twitter` at R330) to reach 500 unique resolved entries at cutoff rank `504`.
- **Manual & SQLite inspection:** Every line `#001`–`#500` of the extracted sample was reviewed manually, and every multi-POS entry, form-of pointer, outgoing `inflections` link, and suspicious `S0` gloss was queried directly in read-only mode against `dictionary-pt.db`.
- **Calibration safeguards applied:**
  - `DANGLING_COLON` hints (18 entries such as `#033 tem`, `#049 vai`, `#057 pode`) are valid multi-row Wiktionary headers (`"inflection of X:"`) followed immediately by `S1`/`S2` grammatical specifications, not dangling definitions. (`#490 espaço` `"space:"` likewise continues into `S1`–`S6` sub-senses.)
  - `FORM_OF_MISSING_TARGET` hints (26 entries) are mostly regex false positives on multi-word contraction glosses (`"contraction of de + o"`, `"contraction of em + a"`, etc.), comparative descriptions (`#023 mais`), or `"of the past"` (`#406 passado`), where all underlying morphemes exist.
  - Isolated single letters without standalone lexical function in Portuguese (`#248 d`, `#277 i`, `#360 c`, `#407 r`, `#482 p`, `#498 s`) legitimately lead with `[character]` letter definitions, unlike `#002 a`, `#003 o`, and `#005 e` where `[character]` buries core articles/prepositions/conjunctions.
  - Genuine high-frequency polysemy (`#012 um`, `#026 foi`, `#042 nos`, `#056 mesmo`, `#176 caso`, `#209 quanto`, `#216 conta`, `#245 preciso`, `#255 direito`, `#271 tarde`, `#278 precisa`, `#295 embora`, `#350 cerca`, `#411 dados`, `#483 pena`) and valid proper names (`#080 brasil`, `#191 paulo`, `#484 portugal`) were not flagged.

---

## Findings by Category

### 1. `wrong_or_missing_first_sense` — `22` issues found

All 22 defects stem from `ranked_entries = 0` (`entries.rank` is `NULL` across the entire DB, and `senses.sort_order` preserves raw English Wiktionary section ordering). As a result, letter-name headers, postal/compass abbreviations, toponyms, pop-culture loans, and rare homographs frequently appear at `sort_order = 0` ahead of top-500 function words and core verb conjugations.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#002` | `2` | `a` | `[character] The first letter of the Portuguese alphabet, written in the Latin script.` | `[article]` feminine singular definite article ('the'); `[prep]` 'to / at'; `[pron]` 'her / it' (at S4–S18) |
| `#003` | `3` | `o` | `[character] The fifteenth letter of the Portuguese alphabet, called ó and written in the Latin script.` | `[article]` masculine singular definite article ('the'); `[pron]` 'him / it' (at S1–S5) |
| `#005` | `5` | `e` | `[character] The fifth letter of the Portuguese alphabet, called ê or é and written in the Latin script.` | `[conj]` 'and' (at S1–S6) |
| `#015` | `15` | `no` | `[noun] abbreviation of noroeste` | `[contraction]` contraction of `em + o` ('in the / on the', at S1) |
| `#016` | `16` | `se` | `[name] abbreviation of Sergipe: a state of Brazil` | `[pron]` reflexive/reciprocal/impersonal pronoun; `[conj]` 'if' (at S1–S15) |
| `#021` | `21` | `como` | `[name] Como (a city and comune, the capital of the province of Como, Lombardy)` | `[adv]` 'how'; `[conj]` 'as / like / because' (buried at S10–S20 behind 10 toponyms) |
| `#034` | `34` | `são` | `[adj] forms the titles of male saints whose names begin with a consonant (except H, which is silent)` | `[verb]` 3pl present indicative of `ser` ('they are', buried at S6) |
| `#072` | `72` | `era` | `[noun] era (time period of indeterminate length, generally more than one year)` | `[verb]` 1sg/3sg imperfect indicative of `ser` ('was / used to be', at S3) |
| `#075` | `75` | `assim` | `[adj] full of; replete` | `[adv]` 'this way; like this; thus; so' (at S1–S2) |
| `#126` | `127` | `estou` | `[intj] hello (a greeting used when answering the telephone)` | `[verb]` 1sg present indicative of `estar` ('I am', at S1) |
| `#143` | `144` | `sim` | `[noun] Sim (any character from The Sims)` | `[intj]` 'yes' (affirmative answer); `[adv]` 'indeed' (at S1–S3) |
| `#155` | `156` | `tinha` | `[noun] ringworm` | `[verb]` 1sg/3sg imperfect indicative of `ter` ('had', buried at S4) |
| `#174` | `176` | `nova` | `[noun] news` | `[adj]` feminine singular of `novo` ('new', buried at S2 behind dated 'news' and astronomy 'nova') |
| `#246` | `248` | `vão` | `[adj] vain` | `[verb]` inflection of `ir`: 3pl present indicative/subjunctive ('they go', buried at S8–S10) |
| `#405` | `409` | `internet` | `[noun] alternative letter-case form of Internet` | `[noun]` 'internet (connection / network)' or `[name]` 'Internet' (S1/S3; S0 is a bare self-folded cross-ref) |
| `#418` | `422` | `olha` | `[noun] a stew prepared with meat, chickpeas, peas and other vegetables` | `[verb]` inflection of `olhar`: 3sg present indicative / 2sg imperative ('looks / look!', at S2–S4) |
| `#429` | `433` | `deixa` | `[noun] cue (action or event that is a signal to do something)` | `[verb]` inflection of `deixar`: 3sg present indicative / 2sg imperative ('leaves / lets', at S2–S4) |
| `#450` | `454` | `forte` | `[noun] strength (pronounced quality), strong suit` | `[adj]` 'strong; forceful; intense' (at S2–S5) |
| `#452` | `456` | `melhores` | `[verb] second-person singular present subjunctive of melhorar` | `[adj]` masculine/feminine plural of `melhor` ('better / best', at S1) |
| `#456` | `460` | `passa` | `[noun] dried fruit` | `[verb]` inflection of `passar`: 3sg present indicative / 2sg imperative ('passes / happens', at S2–S4) |
| `#462` | `466` | `fato` | `[noun] a set of clothing traditionally worn together, such as a uniform or national costume` | `[noun]` 'fact' (pt-BR standard form of `facto`, at S3 behind pt-PT clothing and 'entrails') |
| `#469` | `473` | `si` | `[name] initialism of Sistema Internacional: SI` | `[pron]` 'oneself, yourself, himself, herself, itself' (at S1) |

### 2. `wrong_pos` — `6` issues found

Six of the 22 entries above carry a non-lexical or proper-noun `S0.pos` (`character` or `name`) hijacking a top-500 common Portuguese word. The remaining 16 entries carry a valid lexical POS (`noun`, `adj`, `intj`, `verb`) matching their own `S0.gloss` and are counted under Category 1 only under the calibrated POS rubric.

| #Index | Corpus Rank | Word | Actual (`S0.pos`) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#002` | `2` | `a` | `character` | `article` / `prep` |
| `#003` | `3` | `o` | `character` | `article` |
| `#005` | `5` | `e` | `character` | `conj` |
| `#016` | `16` | `se` | `name` | `pron` / `conj` |
| `#021` | `21` | `como` | `name` | `adv` / `conj` |
| `#469` | `473` | `si` | `name` | `pron` |

### 3. `broken_lemma_or_inflection_link` — `0` issues found

`0 issues found` in the 500 sampled entries. All form-of targets resolve to existing entries with valid senses (including `Internet` folding cleanly to `internet` with substantive senses `S1`–`S3`, and contraction components `de`, `em`, `por`, `per`, `a`, `o`, `os`, `as`, `um`, `uma`, `ele`, `ela`, `eles`, `este`, `esta`, `esse`, `essa`, `isso` all present). Note two non-blocking wiktextract metadata artifacts observed on exact-matched entries in `inflections` (see Structural Health below): `#015 no` carries spurious `comparative` links to `austro-húngaro` and `mandatório`, and `#484 portugal` carries a spurious `alternative` link to `assíntota`.

### 4. `junk_entry` — `0` issues found

`0 issues found` in the 500 sampled entries. Every sampled Portuguese entry represents a valid Portuguese token, letter, or loanword (noting only that `#262 in` enters the top-500 sample via English code-switching in the corpus while mapping to a real, albeit niche, Latin/academic loan entry in Portuguese Wiktionary: `found in the given reference` / `in fashion`).

### 5. `encoding_problem` — `0` issues found

`0 issues found` in the 500 sampled entries. All 500 sampled headwords are valid NFC UTF-8 Portuguese keys, and no sampled `word`, `ipa`, `etymology`, `senses.pos`, `senses.gloss`, or `related_forms` field contains U+FFFD, mojibake, unescaped HTML, raw wiki markup, or stray invisible characters.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw top-500 coverage:** `496 / 500` (**`99.2%`**), all `496` via **`EXACT`** headword matches (0 needed `INFL` fallback).
- **Unresolved tokens (`4`):**
  - Rank `93`: `the` — English definite article (corpus English leak)
  - Rank `168`: `of` — English preposition (corpus English leak)
  - Rank `296`: `and` — English conjunction (corpus English leak)
  - Rank `330`: `twitter` — Unadapted English brand/proper name
- **Estimated genuine missing Portuguese words:** `0 / 4` (and `0 / 4` agglutinative/clitic misses). Even enclitic forms (`-lo`, `-la`, `-los`, `-las`) are supported by explicit entries (`#159 la`, `#306 lo`, `#382 los`) and `ReaderApp`'s Portuguese clitic hook.
- **IPA coverage in sample:** `492 / 500` (`98.4%`) entries have valid IPA; only 8 entries lack IPA (`d`, `i`, `r`, `p`, `estados`, `pontos`, `unidos`, `minutos`).

---

## Full-DB Structural & Encoding Health

- **Referential & schema integrity:** Clean across all `424,120` entries, `579,848` senses, and `415,280` inflections:
  - `0` zero-sense entries
  - `0` empty gloss senses and `0` NULL/empty POS senses
  - `0` orphaned inflections, `0` inflections to zero-sense entries, `0` self-loop inflections
  - `0` `table-tags` / `inflection-template` rows and `0` `error-unrecognized-form` / `form` rows
  - `ranked_entries`: `0` (all `entries.rank` values are `NULL`; `hasLemmaVariants = false`, `hasSourceWord = false`, `sensesRanked = false`)
- **Full-DB encoding anomalies (none inside top-500 sample):**
  - `entries.etymology:control_or_invisible` (`45` entries): `110` occurrences of `U+2060` (Word Joiner from wiktextract etymology trees) and `3` occurrences of `U+202C` (Pop Directional Formatting around RTL Persian citations such as `xá`, `xerxes`).
  - `entries.ipa:wiki_markup` (`1` entry): `ações falam mais alto que palavras` contains unexpanded template markup `[[:Template:pt-IPA[aç:àç]`.
- **Full-DB junk / extraction noise (none inside top-500 sample):**
  - `entries.punct_or_digit_only` (`20` entries): standalone numbers/symbols (`6`, `69`, `100`, `24/7`, `&`, `@`, `+/-`, `⚔`, `“ ”`).
  - `entries.non_target_script` (`519` entries): mostly abbreviations with periods or alphanumeric strings (`cf.`, `et al.`, `etc.`, `a.m.`, `mp3`) and punctuated multi-word proverbs (`azeite, vinho e amigo, o mais antigo`).
  - `senses.boilerplate` (`16` flagged): mostly legitimate English glosses starting with `"see you..."` (`até`, `até logo`, `falou`, `um abraço`), plus 2 genuine cross-reference stubs (`ter: See ter de, ter que.`, `haver: See haver de.`) and 1 wiki-link leak (`merdoso: see :Thesaurus:arrogant`).
  - **Wiktextract `inflections` extraction bugs spotted during audit:**
    1. `comp=no` parameter leakage (`2` rows): `mandatório` and `austro-húngaro` emit `inflected_form = 'no'` with `type = 'comparative'`.
    2. Dialect-tag leakage (`3` rows): `assíntota` emits `inflected_form = 'portugal'` and `'brazil'` (`type = 'alternative'`), and one additional row leaks `'portugal'`/`'brazil'` as alternative forms.

---

## Actionable Recommendations

1. **Populate frequency ranks and reorder `senses` (highest impact — fixes 20–22 of 22 top-500 defects):**
   - Deprioritize `[character]`, `[name]`, `abbreviation of`, `initialism of`, and `alternative letter-case form of` senses whenever a word has core grammatical/lexical senses (`article`, `conj`, `prep`, `pron`, `contraction`, `verb`, `adv`, `adj`) or matches a high-frequency lemma/inflection.
   - Specifically promote verb conjugation senses ahead of minor/archaic noun or adjective homographs on `são`, `era`, `estou`, `tinha`, `vão`, `olha`, `deixa`, and `passa`, and promote `adj` ahead of rare `verb`/`noun` senses on `melhores`, `nova`, and `forte`.
2. **Adopt Brazilian-Portuguese-aware sense priority for dialect splits:**
   - On `fato` (corpus rank 466 vs `facto` at rank 1768), surface `"fact"` ahead of European-Portuguese `"costume/suit"` and archaic `"entrails"`; on `estou`, surface `"I am"` ahead of the Portugal telephone greeting.
3. **Strip self-referential case-folding stubs at build time:**
   - Remove or demote `"alternative letter-case form of <X>"` senses like `#405 internet` (`Internet`) when `<X>` case-folds to the same `entries.word` key and substantive senses already exist.
4. **Clean minor full-DB extraction artifacts in `scripts/build-dictionary.ts`:**
   - Filter wiktextract `inflections` rows where `type = 'comparative'` and `inflected_form = 'no'`, or where `type = 'alternative'` and `inflected_form IN ('brazil', 'portugal')`.
   - Strip `U+2060` / `U+202C` from `etymology`, drop or fix the unexpanded `[[:Template:pt-IPA...` row on `ações falam mais alto que palavras`, and filter `see :Thesaurus:...` / standalone digit-punctuation entries during dictionary build.
