# Norwegian Bokmål (`nb`) Dictionary Quality Audit

- **Language:** Norwegian Bokmål (`nb`, display name `Norwegian`)
- **Release tag:** `dict-nb-2026-11-13`
- **SHA-256:** `25fba0e0ad4e6c957dfcf1080bee4100fa17400ab7b3dcc2545e32b81f09bfc0`
- **File size:** `19.89 MB`
- **Source & dump date:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (`kaikki.org-dictionary-NorwegianBokmål.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `76,215` entries · `96,075` senses · `86,463` inflections · `12,767` related forms · `0` ranked entries
- **Audit date:** `2026-12-04`
- **Sample evaluated:** `500` most frequent distinct resolved entries (`#001` `i` through `#500` `ei`) from `scripts/coverage-corpus-nb.txt` (cutoff rank `R508`, all `500` resolved via `EXACT` headword lookup)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **45 / 500** | Distinct sampled entries with >=1 defect |
| **Sample defect rate** | **9.00%** (`9.0%`) | 95% Wilson CI: **[6.79%, 11.83%]** (`z = 1.96`, `n = 500`) |
| `wrong_or_missing_first_sense` | **40 / 500** (`8.00%`) | Unranked Wiktionary homograph/letter hijacks + `#001 i` missing preposition (`i/languages m to z`) |
| `wrong_pos` | **2 / 500** (`0.40%`) | Non-lexical `character` at `S0` on core words (`#001 i`, `#005 å`) |
| `broken_lemma_or_inflection_link` | **6 / 500** (`1.20%`) | Unranked `rowid` tie-breaks picking wrong/unrelated lemmas (`andre`, `helt`, `sett`, `saken`, `klart`, `helst`) |
| `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-leak, boilerplate-only, or garbage-IPA entries in sample |
| `encoding_problem` | **0 / 500** (`0.00%`) | Zero U+FFFD, mojibake, raw markup, HTML entities, invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **98.4%** (`492 / 500`) | `492` `EXACT` hits, `0` `INFL` hits, `8` unresolved tokens |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `i` at `R1` through `#500` `ei` at `R508`) of `/tmp/lector-dict-audit/bundles/nb-top500.txt`, drawn from `scripts/coverage-corpus-nb.txt` (`4,975` lowercase Norwegian-alphabet tokens from `wordfreq-nb`), skipping the `8` unresolved tokens in the raw top 500 to reach `500` distinct resolved entries.
- **Direct read-only DB inspection:** Every entry showing automated flags or suspicious `S0`/POS/inflection patterns—plus every multi-POS entry, form-of gloss target, and multi-row `inflections` cluster—was inspected directly via read-only `bun:sqlite` / `sqlite3 -readonly` queries against `dictionary-nb.db`.
- **Automated flag calibration (`FLAGS` used as hints only):**
  - `DANGLING_COLON` (`4` flagged: `#183 beste`, `#336 største`, `#418 egne`, `#494 holdt`): All `4` are multi-row Wiktionary headers (`"inflection of <lemma>:"`) followed by grammatical sub-tag rows at `S1+` (`#183 beste`, `#336 største`, and `#494 holdt` are completely valid; `#418 egne` is flagged only because its `S0..S2` `[adj]` header resolves to `egen` `"peculiar, odd"` ahead of `[det]` `"own"` at `S3..S4`).
  - `FORM_OF_MISSING_TARGET` (`1` flagged: `#273 usa`): Naive regex matched `"of the ..."` inside `"initialism of the United States of America: a country in North America: USA"`; verified valid proper noun initialism (`#427 nrk` likewise verified valid).
  - `LETTER_OR_CHAR_S0` (`8` flagged): `#001 i` (`R1`, `"in"`) and `#005 å` (`R5`, infinitive marker `"to"`) are core Norwegian function words hijacked by `[character]` and flagged under both `wrong_or_missing_first_sense` and `wrong_pos`. Conversely, `#208 a`, `#292 s`, `#328 e`, `#345 d`, `#354 m`, and `#461 c` reflect corpus single-letter/abbreviation/hyphen-split artifacts rather than standalone standard Bokmål words and are **not** penalized.
  - `PROPER_NOUN_S0` (`3` flagged: `#075 norge`, `#135 oslo`, `#273 usa`) plus unflagged `#344 bergen`, `#407 sverige`, `#427 nrk`, `#440 europa` are genuine high-frequency country/city/organization names and are **not** penalized.
  - **Valid polysemy / POS-order ties excluded:** Common living words whose `S0` is an everyday modern meaning despite an even more frequent secondary POS (`#010 av`, `#011 for`, `#017 de`, `#019 om`, `#021 så`, `#092 går`, `#117 gang`, `#165 like`, `#188 ønsker`, `#203 bruker`, `#250 laget`, `#262 prøver`, `#272 tro`, `#287 hjelp`, `#327 deler`, `#333 sette`, `#342 prøve`, `#348 jobber`, `#350 mål`, `#371 lag`, `#373 møte`, `#375 spiller`, `#395 leder`, `#399 vant`, `#451 flott`, `#452 følger`, `#465 klare`, `#479 åpne`) are **not** counted as defects.
  - Conversely, manual + SQLite review uncovered **38 additional `wrong_or_missing_first_sense` defects** and **6 `broken_lemma_or_inflection_link` defects** that had no automated flags in `nb-top500.txt`.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 40 / 500, `8.00%`)

All `40` defects arise from `ranked_entries = 0` (`sensesRanked = false`, raw Wiktionary etymology/POS ordering) and one critical Wiktionary subpage extraction split (`#001 i`). Because noun, adjective, and character entries precede verbs, adverbs, determiners, and particles in unranked Wiktionary sections, niche homographs (`sheep`, `alto`, `crotch/groin`, `playground swings`, `liver`, `potato planter`, `erection`), archaic/literary adjectives (`peculiar/odd`, `whole/complete`, `wild`, `wise`), and letter definitions routinely occupy `S0` ahead of top-500 Norwegian vocabulary.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | --- | --- | --- | --- |
| `#001` | `1` | `i` | `[character] The ninth letter of the Norwegian Bokmål alphabet...` (`S1` letter I, `S2 [pron] ye`; `[prep] in` is **absent** from `i`, trapped under `i/languages m to z`) | `[prep] in, inside of` |
| `#005` | `5` | `å` | `[character] The twenty-ninth and last letter...` (`S1-S3 [noun]`, ending with `stream or small river`; `[particle]` at `S4`) | `[particle] to; an infinitive marker placed before a verb in the infinitive` |
| `#034` | `34` | `ble` | `[noun] sheet; a linen cloth or covering` (`S1` shroud, `S2` diaper, `S3-S5` rare verb; `past of bli` at `S6`) | `[verb] past of bli` (`became / was`) |
| `#036` | `36` | `bare` | `[adj] definite singular of bar` (`bar` is R1750; `[adv]` at `S2`) | `[adv] only, merely, just` |
| `#054` | `54` | `få` | `[adj] few` (`[verb]` at `S1-S6`) | `[verb] to get; to have; to obtain; to receive` |
| `#065` | `65` | `får` | `[noun] sheep` (literary/Danish loan; `[verb]` at `S1`) | `[verb] present of få` (`gets`) |
| `#086` | `86` | `alt` | `[noun] alto; contralto` (`[det]` at `S1`, `[pron]` at `S2`) | `[pron] everything, all, anything` / `[det] neuter singular of all` |
| `#137` | `137` | `ville` | `[adj] definite singular of vill` (`vill` is R2367; `[verb]` at `S2-S4`) | `[verb] to want to, be willing to` / `would` |
| `#138` | `138` | `sett` | `[noun] the act or process of setting, placing, or deploying something` (+25 niche noun senses; `se` supine/pp at `S27-S28`) | `[verb] supine / past participle of se` (`seen`) |
| `#160` | `160` | `gir` | `[noun] gear` (`[verb]` at `S1`) | `[verb] present of gi` (`gives`) |
| `#172` | `172` | `vår` | `[noun] spring (season)` (`våren` R1744; `[det]` at `S1-S2`) | `[det] our (belonging to us)` |
| `#174` | `174` | `finne` | `[noun] a Finn (person from Finland)` (`S1` fish fin; `[verb]` at `S2`) | `[verb] to find` |
| `#193` | `193` | `gode` | `[noun] a benefit, blessing, boon` (`S1` good thing; `[adj]` at `S2`) | `[adj] definite singular and plural of god` |
| `#211` | `211` | `mine` | `[noun] a mine (excavation or explosive)` (`[det]` at `S1`) | `[det] plural of min` (`my, mine`) |
| `#216` | `217` | `grunn` | `[adj] shallow (not deep: water, river etc.)` (`[noun]` at `S1-S3`) | `[noun] reason; ground, basis` |
| `#225` | `226` | `hatt` | `[noun] hat (head covering)` (`[verb]` at `S1-S2`) | `[verb] supine / past participle of ha` (`had`) |
| `#230` | `231` | `egen` | `[adj] peculiar, odd` (`S1` obstinate; `[det]` at `S2`) | `[det] own (possessed by someone)` |
| `#231` | `232` | `finner` | `[noun] finder (person who finds something)` (`S1` plural of `finne` `"Finn"`; `[verb]` at `S2`) | `[verb] present of finne` (`finds`) |
| `#242` | `243` | `viser` | `[noun] indefinite plural of vise` (`lyrical poem`; `S1` clock hand; `[verb]` at `S2`) | `[verb] present tense of vise` (`shows`) |
| `#258` | `259` | `satt` | `[noun] a settlement, reconciliation, or agreement...` (`S1-S3` adj sedate/stocky/drunk; `[verb]` at `S4-S6`) | `[verb] past of sitte` (`sat`) / `supine of sette` (`set`) |
| `#266` | `267` | `ganske` | `[adj] whole, complete` (archaic/literary; `[adv]` at `S1-S2`) | `[adv] quite, pretty, fairly` |
| `#282` | `284` | `svært` | `[adj] neuter singular of svær` (`svær` >5000; `[adv]` at `S1`) | `[adv] very` |
| `#337` | `340` | `begynner` | `[noun] beginner` (`nybegynner` is standard Bokmål; `[verb]` at `S1`) | `[verb] present tense of begynne` (`begins`) |
| `#339` | `342` | `holder` | `[noun] holder` (`[verb]` at `S1`) | `[verb] present tense of holde` (`holds`) |
| `#352` | `355` | `tenker` | `[noun] a thinker, philosopher` (`[verb]` at `S1`) | `[verb] present tense of tenke` (`thinks`) |
| `#357` | `360` | `snart` | `[adj] neuter singular of snar` (`snar` >5000; `[adv]` at `S1`) | `[adv] soon, quickly, shortly` |
| `#360` | `363` | `funnet` | `[noun] definite singular of funn` (`funn` R2961; `[verb]` at `S1`) | `[verb] past participle of finne` (`found`) |
| `#380` | `383` | `elsker` | `[noun] a lover (of something...)` (`S1-S2` romantic lover; `[verb]` at `S3`) | `[verb] present of elske` (`loves`) |
| `#400` | `404` | `vise` | `[adj] definite singular/plural of vis` (`vis` R750; `S1` poem; `[verb]` at `S2`) | `[verb] to show` |
| `#412` | `416` | `legger` | `[noun] person, machine or similar that places something` (`S1` layman, `S2` lower legs; `[verb]` at `S3`) | `[verb] present active of legge` (`lays, puts`) |
| `#418` | `423` | `egne` | `[adj] inflection of egen:` + `definite singular` + `plural` (`peculiar, odd`; `[det]` at `S3-S4`) | `[det] definite singular / plural of egen` (`own`) |
| `#429` | `434` | `setter` | `[noun] a person or device that sets, places, or plants something` (`S1-S7` potato planter, typesetter, etc.; `[verb]` at `S8`) | `[verb] present of sette` (`sets, puts`) |
| `#430` | `435` | `skriver` | `[noun] a printer` (`S1` scribe; `[verb]` at `S2`) | `[verb] present tense of skrive` (`writes`) |
| `#431` | `436` | `stå` | `[noun] stop up, stop short, break down` (`S1` stand, `S2` erection; `[verb]` at `S3`) | `[verb] to stand` |
| `#445` | `451` | `lære` | `[noun] education` (`S1` dogma, `S2` study; `[verb]` at `S3-S4`) | `[verb] to learn` / `to teach` |
| `#455` | `461` | `skrevet` | `[noun] definite singular of skrev` (`crotch, groin`; `S1 [adj]`; `[verb]` at `S2`) | `[verb] past participle of skrive` (`written`) |
| `#464` | `470` | `handler` | `[noun] indefinite plural of handel` (`handel` R2336; `[verb]` at `S1`) | `[verb] present tense of handle` (`acts, is about`) |
| `#475` | `482` | `hjelper` | `[noun] a helper` (`[verb]` at `S1`) | `[verb] present of hjelpe` (`helps`) |
| `#483` | `490` | `husker` | `[noun] indefinite plural of huske` (`swing in a playground`; `[verb]` at `S1`) | `[verb] present of huske` (`remembers`) |
| `#486` | `493` | `lever` | `[noun] a liver` (`S1` liver eaten as food; `[verb]` at `S2`) | `[verb] present tense of leve` (`lives`) |

*(Downstream impact: Because `ReaderApp` resolves form-of target lemmas to their stored `S0`, upstream `S0` hijacks on `få`, `ville`, `vår`, `finne`, `egen`, and `stå` also degrade target previews for `#035 vil`, `#065 får`, `#085 fikk`, `#170 fått`, `#186 står`, `#252 våre`, `#391 vårt`, `#411 fant`, and `#473 eget`, as well as `#325 skjønner -> skjønne` [`S0:[adj] definite singular/plural of skjønn` ahead of `to understand`].)*

### 2. Wrong Part of Speech (`wrong_pos`: 2 / 500, `0.40%`)

Two top-500 core function words carry non-lexical `S0.pos = 'character'` ahead of their dominant grammatical POS (`prep` and `particle`). Zero entries in the sample (or DB) have `NULL`, empty, or invalid POS tags, and zero entries have a lexical `S0.pos` directly contradicting `S0.gloss`. *(The remaining 38 entries in Category 1 carry valid lexical POS tags matching their minor homograph `S0` glosses—predominantly `noun` or `adj` overriding `verb`, `adv`, or `det`—and are counted only under Category 1.)*

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#001` | `1` | `i` | `character` (`The ninth letter of the Norwegian Bokmål alphabet...`) | `prep` (`in`) |
| `#005` | `5` | `å` | `character` (`The twenty-ninth and last letter of the Norwegian Bokmål alphabet...`) | `particle` (`to`, infinitive marker) |

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 6 / 500, `1.20%`)

Zero `inflections` rows are orphaned, zero point to zero-sense entries, zero self-loop, and zero `S0` form-of headers point to missing targets (only secondary sense `#239 penger` `S1` `"plural of penge"` references absent Danish/rare singular `penge`). However, because `entries.rank` is `NULL` across all `76,215` entries, `selectInflectionLemma` (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`) orders competing lemmas strictly by `inflections.rowid` and selects a wrong, unrelated, or non-Bokmål lemma first on **6** inflected top-500 words:

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row | Expected Winning Lemma |
| --- | --- | --- | --- | --- |
| `#058` | `58` | `andre` | `rowid=14607 -> andré (alternative)` (`[name]` French given name, >5000) | `annen (definite)` (`rowid=14608`, R222) |
| `#088` | `88` | `helt` | `rowid=8969 -> hela (alternative)` (`[verb] past tense of hele`, >5000) | `hel (neuter,singular)` (`rowid=8970`, R1318) |
| `#138` | `138` | `sett` | `rowid=1848 -> sette (imperative)` (`[verb] to seat/put`, R336) | `se (participle,past)` (`rowid=1849`, R76) |
| `#299` | `301` | `saken` | `rowid=1605 -> sake (definite,singular)` (`[noun] saké (Japanese rice wine)`, >5000) | `sak (definite,singular)` (`rowid=1607`, R525; `saka` at `rowid=1606`) |
| `#316` | `319` | `klart` | `rowid=6774 -> klara (alternative)` (`[verb] simple past of klare`, >5000) | `klar (neuter,singular)` (`rowid=6775`, R352) |
| `#433` | `438` | `helst` | `rowid=38239 -> helse (participle,past)` (`[noun] health` / removed verb `helse`, superseded by `hilse`) | `gjerne (superlative)` (`rowid=38240`, R238) |

*(Note: At runtime, exact headword matches mask these `inflections` collisions on `EXACT` surface lookups, except when `selectInflectionLemma` / `selectInflectionLemmas` is consulted directly. Three further inflected forms put an acceptable spelling variant ahead of the primary Bokmål lemma (`#286 gamle -> gammal` before `gammel`, `#408 kommet -> kommen` before `komme`, `#463 ga -> gav` before `gi`), and `#231 finner` / `#242 viser` lack `finne(present)` / `vise(present)` rows in `inflections` altogether. Meanwhile, non-inflected base lemmas carry noisy incoming `alternative`/`imperative`/`no-plural` rows such as `#432 form -> nudel(plural), enhver(no-plural)...` [10 spurious rows from template `"plural form"` / `"no plural form"` parsing], `#472 arbeid -> arbeidsbok(imperative)`, `#064 bli -> blive(alternative)`, `#056 mer -> personligere(alternative)`, and `#162 mest -> personligst(alternative)`.)*

### 4. Junk Entries (`junk_entry`: 0 / 500, `0.00%`)

`0 issues found` in the 500 sampled entries. All `500` entries are valid Norwegian words, letters, or standard proper nouns/initialisms with accurate English glosses and clean IPA transcriptions where present (`213 / 500` = `42.6%` IPA coverage in sample).

### 5. Encoding Problems (`encoding_problem`: 0 / 500, `0.00%`)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word`, `entries.ipa`, `entries.etymology`, `senses.pos`, `senses.gloss`, `related_forms`, and `inflections` values are clean NFC UTF-8 without `U+FFFD`, mojibake, raw wiki/HTML markup, or stray control/invisible characters.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-nb.txt` (`4,975` tokens from `wordfreq-nb`).
- **Raw top-500 coverage:** **98.4%** (`492 / 500` resolved via `EXACT` headword lookup; `0` via `INFL` or fallback; `8` unresolved).
- **Breakdown of the `8` unresolved raw tokens:**
  - **English corpus leaks (`2`):** `the` (`R214`), `of` (`R399`).
  - **Regular Norwegian genitive `-s` noun forms (`3`):** `norges` (`R273`, base `norge` at `R75`), `dagens` (`R422`, base `dag`/`dagen` at `R108`/`R305`, also lexicalized as `"today's"`), `verdens` (`R499`, base `verden` at `R207`). Neither `entries` nor `inflections` contains `-s` genitives for these nouns.
  - **Genuine missing Norwegian tokens/abbreviations (`3`):** `ca` (`R311` — neither `ca`, `ca.`, nor `circa` exists in DB), `frp` (`R447` — neither `frp` nor `fremskrittspartiet` exists in DB), `ok` (`R473` — neither `ok`, `okay`, nor `o.k.` exists in DB).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `76,215` entries).
- **Relational integrity:** `0` zero-sense entries, `0` empty gloss senses, `0` `NULL`/empty POS rows, `0` orphaned inflections, `0` inflections pointing to zero-sense entries, `0` self-loop inflections, `0` `table-tags`/`inflection-template` rows, and `0` bare `form` rows.
- **Inflection tag anomalies:** `24` `error-unrecognized-form` rows (including `#492 basert -> basere` with `error-unrecognized-form,participle,past`, plus `simulert`, `kopiert`, `akseptert`, etc.), `3` `canonical` rows (`expressions -> vær`, `markér -> marker`, `knall! -> knall`), `2` `no-plural` rows leaking `"form"` (`form -> enhver`, `form -> annenhver`), and `10` total spurious `plural`/`definite` template rows mapped onto `inflected_form = 'form'`.
- **Full-DB encoding scan (none inside top-500 sample):**
  - `entries.etymology:control_or_invisible` (`4` entries): `U+202C` (Pop Directional Formatting) in `abakus` and `abasist` around Phoenician script, and `U+2060` (Word Joiner) in `abelmoskus` and `abelmoskusfiber` around `/⁠mušk⁠/`.
  - `inflections.form:control_or_invisible` (`1` row): `rowid=83132` `lau­vtynn -> løvtynn` contains a `U+00AD` soft hyphen.
  - `related_forms`: `0` encoding issues across all `12,767` rows; `0` `wiki_markup`, `html`, `pua_or_idc`, `U+FFFD`, or non-NFC keys DB-wide.
- **Full-DB junk & extraction artifacts (none inside top-500 sample):**
  - **Wiktionary split-page leak (`1` critical row):** `i/languages m to z` (`6` senses) holds the real Norwegian Bokmål preposition `i` (`in, inside of`, `for, in, during`, `in`, `pertaining to, in reference to`) orphaned from `word = 'i'`.
  - `entries.non_target_script` (`157` entries): mostly abbreviations with periods (`nov.`, `apr.`), alphanumeric terms (`a4`, `17. mai`, `10-øring`), and slash entries (`a/s`, `dd/mm/åå`, `dd/mm/åååå`, `i/languages m to z`).
  - `entries.punct_or_digit_only` (`2` entries): `-'` (genitive enclitic marker) and `-"-` (ditto mark).
  - `senses.boilerplate` (`4` automated hits: `snakkes`, `blingse`, `vi sees`): all `4` are valid English glosses containing `"see..."`; `0` `See ...` / `rfdef` / `Deprecated` stubs exist in the DB.

---

## Actionable Recommendations

1. **Merge `i/languages m to z` back into `i` during dictionary build (`scripts/build-dictionary.ts`):** Strip `/languages ...` Wiktionary subpage suffixes from extracted headwords (or explicitly merge `i/languages m to z` into `i` with `[prep]` senses ranked first) so the `#1` Norwegian word `i` actually carries `"in"`.
2. **Populate `entries.rank` and reorder `senses` (`sensesRanked`):**
   - Import `scripts/coverage-corpus-nb.txt` ranks into `entries.rank` so `selectInflectionLemma` prefers `annen`, `hel`, `se`, `sak`, `klar`, and `gjerne` over `andré`, `hela`, `sette`, `sake`, `klara`, and `helse` (`andre`, `helt`, `sett`, `saken`, `klart`, `helst`), and prefers standard Bokmål lemmas (`gammel`, `komme`, `gi`) over regional/archaic variants (`gammal`, `kommen`, `gav`).
   - Reorder `senses` so `[character]` (`i`, `å`), literary/archaic/dialectal nouns (`ble`, `får`, `satt`, `ganske`, `skrevet`, `stå`), rare inflected adjectives (`bare`, `ville`, `svært`, `snart`, `vise`, `egne`), and secondary `-er` agent nouns (`finner`, `viser`, `begynner`, `holder`, `tenker`, `elsker`, `legger`, `setter`, `skriver`, `handler`, `hjelper`, `husker`, `lever`) never bury core function words, adverbs, or present/past/participle verb forms.
3. **Fix wiktextract `inflections` extraction noise & missing `-er` / `-s` links:**
   - Filter template-label leaks where `inflected_form = 'form'` (`no-plural`, `"plural form"` artifacts on `enhver`, `nudel`, `matvare`, etc.), `canonical` rows (`expressions -> vær`, `knall! -> knall`), and spurious `imperative` leaks (`arbeid -> arbeidsbok`).
   - Emit missing present-tense `inflections` rows (`finner -> finne`, `viser -> vise`) and consider lightweight `-s` genitive resolution (e.g., `norges -> norge`, `dagens -> dag/dagen`, `verdens -> verden`) plus adding missing everyday tokens (`ca`/`ca.`, `ok`/`okay`, `frp`).
4. **Strip invisible control characters at build time:** Strip `U+00AD`, `U+202C`, and `U+2060` across `entries.etymology` (`4` rows) and `inflections.inflected_form` (`1` row).
