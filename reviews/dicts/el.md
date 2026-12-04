# Greek (`el`) Dictionary Quality Audit

- **Language:** Greek (`el`)
- **Release tag:** `dict-el-2026-11-13`
- **SHA-256:** `3168dd47cb5a19682d755b952b16971d6c711c223fe6c433fea7501b039f9919`
- **File size:** `105.27 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Greek.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `81,208` entries · `113,215` senses · `568,405` inflections · `20,473` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-el.txt` (cutoff rank `R507`; all `500` sampled distinct entries matched via `EXACT` lookup)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **46 / 500** | Distinct sampled entries with ≥1 defect (`#122` spans 4 categories; `#005`, `#075`, `#360`, `#392` span 2) |
| **Defect rate** | **9.20%** (`9.2%`) | 95% Wilson CI: **[6.97%, 12.05%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **14 / 500** (`2.80%`) | Letter hijacks (`η`, `α`), unexplained acronym stub (`απο`), toponym (`ελληνικό`), military/regional/archaic homographs |
| 2. `wrong_pos` | **4 / 500** (`0.80%`) | Non-lexical `character` (`η`, `α`) and `name` (`απο`, `ελληνικό`) at `S0` |
| 3. `broken_lemma_or_inflection_link` | **34 / 500** (`6.80%`) | `η` (`[character]`) winning 11 definite articles, `τα` winning 15 pronouns, 5 bare-suffix/idiom leaks (`αν`, `όταν`, `είτε`, `ας`, `στον`), `δει`/`μέτρα` `rowid` losses, dangling `απο -> Α.Π.Ο.` |
| 4. `junk_entry` | **1 / 500** (`0.20%`) | `#122 απο` contains solely an unexplained acronym alias (`alternative form of Α.Π.Ο.`) lacking `από` (`from`) |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | `0 issues found` across sampled `word`, `ipa`, `etymology`, `senses`, `inflections`, and `related_forms` |
| **Top-500 raw coverage** | **99.8%** (`499 / 500`) | `493` `EXACT` + `5` `INFL` (`unaccented`) + `1` `STRIP` (`ό -> ο`), `1` unresolved (`R311 υπό`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `και` at `R1` through `#500` `αξίζει` at `R507`) in `/tmp/lector-dict-audit/bundles/el-top500.txt`, drawn from `scripts/coverage-corpus-el.txt` (`4,801` tokens from `wordfreq-el`, with final `σ` normalized to `ς`). Seven raw ranks between `R1` and `R507` were skipped in constructing the distinct-500 sample: `6` tonos-stripped duplicates resolving to already-seen entries (`R155 ειναι -> είναι`, `R209 οτι -> ότι`, `R260 ό -> ο`, `R361 ενα -> ένα`, `R447 ηταν -> ήταν`, `R454 αυτο -> αυτό`) and `1` unresolved token (`R311 υπό`).
- **Direct SQLite & `ReaderApp` verification:** Every entry `#001`–`#500` was read line-by-line and verified read-only against `/tmp/lector-dict-audit/dbs/dictionary-el.db` (all `senses`, `ipa`, `etymology`, `related_forms`, and outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid`) as well as against `ReaderApp`'s `buildEntry` / `parseFormOfGloss` pipeline (`api/src/lib/lookup/entry.ts`).
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`8` flagged):** `#002 το`, `#115 καλό`, `#149 γίνεται`, `#179 ίδιο`, `#189 ίδια`, `#208 πρώτο`, `#277 ποια`, and `#371 μωρό` (plus unflagged `#030 ένα`) use standard Wiktionary multi-row headers (`"inflection of <lemma>:"` or `"a, an:"`) followed immediately by `S1+` grammatical sub-tags. None is flagged for the colon syntax (`#002 το` is flagged solely for `η` beating `ο` in `inflections`, and `#371 μωρό` solely because archaic `μωρός` `"stupid"` buries `"baby"`).
  - **`LETTER_OR_CHAR_S0` (`11` flagged):** Nine single-letter corpus artifacts reflect `wordfreq` apostrophe/period/numeral splitting (`#085 κ` from `κ.`, `#123 μ` from `μ'`/`μ.`, `#180 γ` from `Γ'`, `#246 δ` from `δ'`/`Δ'`, `#302 τ` from `τ'`, `#365 π` from `π'`/`π.χ.`, `#484 ι` from `Ι'`/Roman numeral, `#064 ς` from `extract.ts` converting `R64 σ` [`σ'`] to final `ς`, and `#279 ω` from `Ω`/`ω.`/`ω!`), while `#144 ν` (`ν'`/`Ν.`) and `#163 β` (`Β'`) open with valid abbreviations (`νότος`, `βόρειος`). None of those `11` non-standalone tokens is penalized (elided contractions `μ'`, `σ'`, `τ'`, `απ'`, `γι'` exist separately in `entries` and are handled by `api/src/lib/lookup/lang/el.ts`). By contrast, **`#005 η`** (`R5`, feminine definite article `"the"`) and **`#075 α`** (`R75`, standalone spoken interjection `"ah, oh"` with `9` `[intj]` senses `S1–S9`, parallel to `#145 ε` at `R145`) ARE standalone Greek words hijacked by `[character]` letter definitions and are flagged.
  - **`SELF_LOOP_INFL` (`4` flagged):** `#033 τι`, `#037 αν`, `#169 δυο`, and `#217 εν` carry self-referential `alternative` rows in `inflections`. Self-loops on `τι`, `δυο`, and `εν` are noted under Structural Health rather than penalized as broken links (`#037 αν` IS flagged because its winning row `rowid=83648` maps `αν -> διαβαίνω`). Note also on `#033 τι` vs `#027 τις`: `#033 τι` validly opens with `[pron] what?`, and `#027 τις` validly opens with `[article] feminine accusative plural of ο` (dominant Modern Greek use); `#033 τι`'s `INFL` row #1 (`τις(neuter)`) reflects the merged Ancient/formal interrogative pronoun `τίς` at `S2` of `τις`.
  - **`PROPER_NOUN_S0` (`5` flagged) & `ABBREV_S0` (`1` flagged):** `#097 ελλάδα`, `#214 αθήνα`, `#296 ελλάδας`, `#297 ηπα` (`USA`), `#308 έλληνες`, `#368 ευρώπη`, and `#395 θεσσαλονίκη` are genuine top-500 proper nouns/acronyms; only **`#122 απο`** and **`#360 ελληνικό`** are proper-noun hijacks of core Greek words.
  - **Tonos-stripped corpus forms & apostrophe contractions:** `#188 οχι` (`misspelling of όχι`), `#221 γι` (`misspelling of γι’ -> για`), and `#496 τί` (`Polytonic spelling of τι;`) resolve to valid targets (`#496` lacks a bundle `FORM_OF` tag only due to the trailing semicolon in `"τι;"`). `#107 απ` (`[intj]`, from `wordfreq` splitting `απ'`) is a legitimate Greek onomatopoeic interjection (`απ'` exists separately).
  - **Valid living dual-POS polysemy excluded:** `#014 σε` (`[pron] you` before `[prep] to/at/in`), `#129 άλλο` (`[adv] any more` before `[pron] other`), `#206 όλο` (`[adv] always/constantly`), `#239 βράδυ` (`[adv] at night`), `#274 δω` (`[adv] here` before `βλέπω`), `#281 αλήθεια` (`[adv] really`), `#227 συνέχεια` (`[adv] continuously`), `#361 ευχαριστώ` (`[intj] thank you` before `[verb]`), `#431 πολλοί` (`[noun] the majority`), `#433 τρίτη` (`[noun] Tuesday`), `#459 ίδιος` (`[adj] own/same`).

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 14 / 500)

Zero entries have missing senses or empty glosses, and all `8` `DANGLING_COLON` entries carry sub-tags at `S1+`. However, **14 entries** place a letter name, unexplained acronym alias, Athens suburb, military jargon, archaic/Katharevousa homograph, or literary adjective form ahead of the core Modern Greek meaning at `sort_order = 0`.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | ---: | --- | --- | --- |
| `#005` | 5 | `η` | `[character] Lower-case eta, the seventh letter of the modern Greek alphabet.` (`[article]` at `S1`, `S4`) | `[article]` feminine nominative singular of `ο` (`the`) |
| `#057` | 57 | `πρέπει` | `[verb] to be fit for, to be worthy of, deserve` (archaic/literary personal sense ahead of `S1`) | `[verb]` `must, have to, ought` |
| `#063` | 63 | `μέσα` | `[adj] neuter nominative/accusative/vocative plural of μέσος (mésos)` (`middle, mid`; `[adv]` at `S2–S11`) | `[adv]` `in, inside` |
| `#075` | 75 | `α` | `[character] Lower-case άλφα (álfa, “alpha”), the first letter...` (`[intj]` at `S1–S9`, `[num]` `1` at `S11`) | `[intj]` `ah, ooh, oh, wow` (or `[num]` `1`) |
| `#088` | 88 | `παιδιά` | `[noun] childish play, fun, sport, game` (obsolete/Ancient `/peðiˈa/` ahead of `S1` plural of `παιδί`) | `[noun]` plural of `παιδί` (`children, kids`) |
| `#122` | 122 | `απο` | `[name] alternative form of Α.Π.Ο. (A.P.O.)` (sole sense; lacks unaccented `από` `"from"` entirely) | `[prep]` misspelling/unaccented form of `από` (`from`) |
| `#168` | 169 | `χώρα` | `[noun] main town or village` (island *Chora* ahead of `S1`: `country, homeland`) | `[noun]` `country, homeland` |
| `#300` | 303 | `σειρά` | `[noun] class (military; persons subject to the same intake)` (ahead of `S1` `line`, `S2` `order`, `S3` `turn`, `S4` `series`) | `[noun]` `line; order/sequence; turn; series` |
| `#315` | 319 | `πας` | `[det] every, any` (`S1`: `whole, all` — Katharevousa fossil; `S2–S4`: 2sg of `πάω`/`πηγαίνω` `"you go"`) | `[verb]` 2sg present/dependent of `πάω`/`πηγαίνω` (`you go`) |
| `#339` | 343 | `φίλε` | `[adj] vocative masculine singular of φίλος (fílos)` (ahead of `S1 [noun] vocative singular of φίλος`) | `[noun]` vocative singular of `φίλος` (`friend`) |
| `#360` | 365 | `ελληνικό` | `[name] Elliniko (suburb of the capital of Greece, Athens)` (ahead of `S1–S2 [adj]` `"Greek"`) | `[adj]` neuter/masc.acc. singular of `ελληνικός` (`Greek`) |
| `#371` | 376 | `μωρό` | `[adj] inflection of μωρός (morós):` (`stupid, silly, daft`; `S3 [noun] baby, infant`) | `[noun]` `baby, infant` |
| `#392` | 397 | `αυτού` | `[adv] there` (colloquial/regional adverb ahead of `S1 [det] genitive m/n singular of αυτός`, `S2–S3 [pron] his/its`) | `[det]`/`[pron]` genitive m/n singular of `αυτός` (`of this; his; its`) |
| `#446` | 452 | `φίλοι` | `[adj] nominative masculine plural of φίλος (fílos)` (`S1 [adj]` vocative; `S2–S3 [noun] plural of φίλος`) | `[noun]` plural of `φίλος` (`friends`) |

*(Downstream `ReaderApp` impact: `buildEntry` inherits `S0` hijacks on `#057 πρέπει`, `#168 χώρα`, `#339 φίλε`, `#446 φίλοι`, and `#371 μωρό` — displaying `"to be fit for, to be worthy of, deserve"` for `#359 έπρεπε`, `"main town or village"` for `#358 χώρας`/`#458 χώρες`, `"stupid, silly, daft, simple"` for `#371 μωρό`, and filtering `φίλος` strictly to literary `[adj]` `"friendly, dear, beloved"` while hiding `"friend"` on both `φίλε` and `φίλοι`. Outside the top-500 sample, `λεπτό` opens with `[adj]` `"thin, skinny"` ahead of `S2 [noun] minute`, affecting `#370 λεπτά`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 4 / 500)

Four top-500 entries receive a non-lexical `S0.pos` (`character` or `name`) overriding a core Greek article, interjection, preposition, or adjective. Zero entries have `NULL`, empty, or invalid POS tags, and zero entries have a POS tag directly contradicting `S0.gloss`.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#005` | 5 | `η` | `character` (`Lower-case eta, the seventh letter...`) | `article` |
| `#075` | 75 | `α` | `character` (`Lower-case άλφα (álfa, “alpha”)...`) | `intj` / `num` |
| `#122` | 122 | `απο` | `name` (`alternative form of Α.Π.Ο. (A.P.O.)`) | `prep` (`από`) |
| `#360` | 365 | `ελληνικό` | `name` (`Elliniko (suburb of the capital of Greece, Athens)`) | `adj` (`ελληνικός`) |

*(Entries whose `S0` carries a valid lexical POS matching a minor homograph—`πρέπει`, `μέσα`, `παιδιά`, `χώρα`, `σειρά`, `πας`, `φίλε`, `μωρό`, `αυτού`, `φίλοι`—are counted under Category 1 only per rubric.)*

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 34 / 500)

Zero `inflections` rows are orphaned and zero point to zero-sense entries. However, **34 sampled entries** suffer from broken `inflections` or `form-of` links across five distinct patterns:

1. **Definite-article paradigm collision (`11` inflected forms of `ο` → `η` `[character]`):** Wiktionary's Greek definite-article declension table emits all inflected forms from `η` (`rowid` `233`–`361`) one row ahead of `ο` (`rowid` `234`–`362`). Because `entries.rank` is `NULL`, `selectInflectionLemma` selects `η` (whose `S0` is `[character] Lower-case eta`) ahead of `ο` (`[article]`) on all `11` inflected definite articles:
   - `#002 το` (`rowid=233`), `#004 του` (`rowid=272`), `#007 την` (`rowid=335`), `#008 της` (`rowid=286`), `#012 τα` (`rowid=259`), `#017 τον` (`rowid=310`), `#021 οι` (`rowid=245`), `#022 των` (`rowid=298`), `#024 τη` (`rowid=323`), `#025 τους` (`rowid=347`), `#027 τις` (`rowid=361`).
2. **Personal-pronoun table hijack (`15` inflected/oblique/variant pronoun forms → `τα` `[article]`):** Wiktionary's full `{{el-personal pronouns}}` table is attached to `τα` (`rowid` `386`–`443`), making neuter plural article `τα` (`[article]`) beat `αυτός` / `εμάς` / `εσάς` / `εμένα` (or stand as the sole `inflections` row) on `15` inflected/oblique pronouns:
   - **9 forms of `αυτός`:** `#041 αυτό` (`388 -> τα` vs `389 -> αυτός`), `#055 αυτή` (`386 -> τα` vs `387`), `#083 αυτά` (`402 -> τα` vs `404`), `#172 αυτές` (`399 -> τα` vs `401`), `#215 αυτοί` (`396 -> τα` vs `398`), `#269 αυτούς` (`439 -> τα` vs `441`), `#304 αυτόν` (`437 -> τα` sole row; `αυτός` absent), `#355 αυτήν` (`438 -> τα` sole row; `αυτός` absent), `#392 αυτού` (`417 -> τα` vs `418`).
   - **6 oblique/variant personal pronouns:** `#023 μου` (`426 -> τα` sole row), `#026 μας` (`428 -> τα` vs `429 -> εμάς`), `#034 σας` (`430 -> τα` vs `431 -> εσάς`), `#035 σου` (`427 -> τα` sole row), `#417 εμένα` (`413 -> τα` sole row), `#493 μένα` (`432 -> τα` vs `433 -> εμένα`).
3. **Corrupted bare-ending / multi-word phrase leaks onto function words (`5`):**
   - `#037 αν` (`R37`): `rowid=83648` maps `αν -> διαβαίνω` (`to cross, traverse`, 3pl past) from a template emitting bare `-αν` without stem (`διάβηκ-`).
   - `#038 στον` (`R38`): sole row `rowid=164919` maps `στον -> μιλώ στον ενικό` (`[phrase] address / speak informally`).
   - `#045 όταν` (`R45`): sole row `rowid=246164` maps `όταν -> σαλπάρω` (`to set sail`) from a template emitting bare passive imperfect ending `-όταν`.
   - `#117 ας` (`R117`): sole row `rowid=114295` maps `ας -> αισώπειος` (`Aesopian`) from a template emitting bare fem.gen.sg ending `-ας`.
   - `#356 είτε` (`R360`): all rows map `είτε -> έλκω` (`rowid=166628`) and `σαλπάρω` (`rowid=166629`) from templates emitting bare passive ending `-είτε`.
4. **Unranked `rowid` homograph inversions (`2`):**
   - `#264 μέτρα` (`R267`): `rowid=30526 -> μετράω` (`[verb] to count, measure`, 2sg imperative) ahead of `rowid=30527 -> μέτρο (plural)` (`[noun] measure, measurement`, matching `S0`).
   - `#332 δει` (`R336`): `rowid=7509 -> δέω` (`[verb] archaic: to make possible`) ahead of `rowid=7510 -> βλέπω` (`[verb] to see`, matching `S0`).
5. **Dangling `form-of` target (`1`):**
   - `#122 απο` (`R122`): `S0` `"alternative form of Α.Π.Ο. (A.P.O.)"` parses `targetKey = "α.π.ο"`, which does not exist in `entries` (`entries` keys `α.π.ο.` with a trailing dot).

*(Note on masked base-lemma noise: Non-inflected base pronouns and prepositions `#006 με`, `#014 σε`, `#073 εγώ`, `#148 αυτός`, `#152 εσύ`, `#181 εμείς`, and `#247 εσείς` also carry `τα` in `inflections`; `#010 ο` and 8 other single-letter entries carry `unaccented` reverse links to combining-diacritic IPA symbols [`ο -> ο̈`, `α -> α̈`, `κ -> κ̇`, `ν -> ν̇`, `γ -> γ̑`, `ω -> ω̈`, `τ -> τ͑`, `π -> π͑`, `ι -> ϊ`]; and base nouns/verbs carry cross-lemma `m/f` or passive links [`πατέρας <-> μητέρα`, `λέω -> λέγομαι`, `βλέπω -> βλέπομαι`, `παρά -> παράς`, `αλλά/μεγάλη -> μέγας`, `είπα -> λέγω`]. Because `EXACT` headword lookup wins on all of those base forms, they are noted here rather than counted as broken surface links.)*

---

### 4. Junk Entries (`junk_entry`: 1 / 500)

| #Index | Corpus Rank | Word | Actual | Expected |
| --- | ---: | --- | --- | --- |
| `#122` | 122 | `απο` | Sole sense is `[name] alternative form of Α.Π.Ο. (A.P.O.)` — an unexplained, dangling acronym stub completely lacking the high-frequency Modern Greek preposition `από` (`"from"`) | Unaccented/misspelling cross-ref to `από` (`"from"`), or full substantive definition |

*(All other `499` sampled entries are valid Modern Greek lexemes, inflections, proper names, or `wordfreq` single-letter corpus tokens with valid English glosses and clean IPA where present: `284 / 500` = `56.8%` IPA coverage in the sample.)*

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are valid NFC UTF-8, and zero sampled rows across `entries.word`, `entries.ipa`, `entries.etymology`, `senses.pos`, `senses.gloss`, `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, or stray control/invisible characters. *(IPA diacritic `U+031E` combining down tack below in `/o̞/`, `[ˈo̞çi]`, `[ne̞]`, `[e̞ˈci]`, `[pe̞xˈniði]` is standard narrow IPA notation.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-el.txt` (`4,801` Greek-block tokens from `wordfreq-el`, final `σ` normalized to `ς`).
- **Raw top-500 coverage:** **`99.8%`** (`499 / 500` resolved: `493` `EXACT` headword hits + `5` `INFL` `unaccented` hits [`ειναι`, `οτι`, `ενα`, `ηταν`, `αυτο`] + `1` `STRIP` mark-stripped hit [`ό -> ο`]).
- **Sole unresolved token (`1`):**
  - **Rank `311` — `υπό`:** Core Modern Greek preposition meaning *"under, beneath, by"* (used constantly in modern phrases like `υπό την`, `υπό το`, `υπόψη`, `υπόθεση`). Neither monotonic `υπό`, polytonic `ὑπό`, nor unaccented `υπο` exists anywhere in `entries` or `inflections`.
- **Estimates:** `raw_unresolved = 1`, `genuine_missing_estimate = 1`, `agglutinative_or_clitic_estimate = 0`.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking flags:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `81,208` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` `inflections` pointing to zero-sense entries, and `0` `table-tags`/`inflection-template` rows.
- **Inflection anomalies (`568,405` rows):**
  - `80,228` `unaccented` alias rows (`markStrippedAliases`), `12,633` `alternative` rows, `419` `canonical` rows, `1` bare `form` row, **`347` `error-unrecognized-form` rows** (including bare suffix artifacts `‑ώμεθα`, `‑άσθε` and bracketed `φυόταν[ε]`), and **`114` `self_loop_inflections`** (including `#033 τι`, `#037 αν`, `#169 δυο`, `#217 εν`).
  - **`5,758` hyphen-prefixed bare suffix rows** (`-%` / `‑%`) and unprefixed bare endings (`-αν`, `-όταν`, `-είτε`, `-ας`) leak from Greek Wiktionary conjugation/declension templates into `inflections`.
  - **`related_forms` (`20,473` rows):** `9` rows hold placeholder `'—'` (including `#006 με`, `#023 μου`, `#026 μας`, `#034 σας`, `#035 σου`, `#417 εμένα`), and `#076 μέχρι` carries grammar note `μέχρι να [with present or future tense verb]`.
  - **DB-wide IPA sparsity:** Only `20,180 / 81,208` (`24.85%`) entries store `ipa` (`61,028` lack `ipa`, mostly inflected entries).
- **Full-DB encoding & junk scan (none inside top-500 sample):**
  - `entries.etymology:control_or_invisible` (`6` entries): `U+2060` (`WORD JOINER`) inside `/⁠...⁠/` etymology transliterations (`κύπρος`, `άλφα`, `ζιρκόνιο`, `σιδώνα`, `γουδί`, `σιμίτι`).
  - `senses.gloss:wiki_markup` (`1` sense): `αγουροθερίζω: "to die [early]]"`. (Plus minor Wiktionary prose typo `"misspelling of of εκ."` at `#284 εκ` `S1`.)
  - `inflections.form:wiki_markup` (`2` rows): `{[παρ[εξετράπησαν]]}` and `{[παρ[εξετραπησαν]]}` -> `παρεκτρέπω`.
  - `entries.word:mixed_script` (`4` entries) & `inflections.lemma:mixed_script` (`4` rows): `κώδικας qr`, `κώδικες qr`, `χωνί büchner`, `χωνιά büchner`.
  - `inflections.form:mixed_script` (`289` rows): Wiktionary Latin-homoglyph typos inside Greek words (`βοηθούσαv`, `θαυμαστότatος`, `mωυσήδες`, `aτσίγγανος`) plus cross-script `alternative`/`regional` aliases (`soma -> σώμα`, `porta -> πόρτα`, `language -> άντρας`).
  - `entries.punct_or_digit_only` (`35` entries: Morse code `.-`, `---`, punctuation `;`, `-`, `...`, `“ ”`, `« »`) and `entries.non_target_script` (`274` entries: single Latin letters `b`, `d`, `g`, `h`, `q`, `,δ`–`,η`, `◌̈`, and period abbreviations `π.χ.`, `π.μ.`, `μ.μ.`, `α.π.ο.`).
  - `senses.boilerplate` (`30` automated hits, mostly `"see ..."` cross-references like `λευκός: see Expressions...`, `άγιος: see άγιος...`, `κλείνω: see κλείνομαι`, plus 2 English false hits `"see you later"` on `γεια χαρά` and `τα λέμε`); `senses.stub_lt2` (`1`: `εγώ: "I"`).

---

## Actionable Recommendations

1. **Add missing core preposition `υπό` (`R311`) to `dictionary-el.db`:** Ensure `υπό` (plus polytonic `ὑπό` and unaccented `υπο` alias) is extracted or supplemented from curated Greek data so a top-315 core preposition does not miss lookup.
2. **Populate `entries.rank` and clean `inflections` paradigm dumps (fixes 33 of 34 link defects):**
   - Rank `entries` from `scripts/coverage-corpus-el.txt` so `ο` beats `η`, `αυτός`/`εμάς`/`εσάς`/`εμένα` beat `τα`, `μέτρο` beats `μετράω` (`#264 μέτρα`), and `βλέπω` beats archaic `δέω` (`#332 δει`).
   - Filter out full-paradigm cross-cell dumps on `η` and `τα` (`{{el-personal pronouns}}` and definite-article non-`ο` copies), filter bare-ending/hyphenated suffix rows (`-αν`, `-όταν`, `-είτε`, `-ας`, `-%`), exclude multi-word phrases (`μιλώ στον ενικό`) from single-token `inflections`, and prune `self_loop_inflections` (`114` rows).
3. **Fix unaccented `απο` (`#122`) and period-terminated abbreviation aliases:** Either merge or prioritize unaccented `απο -> από` ahead of `Α.Π.Ο.` (or populate `Α.Π.Ο.`'s full definition `"Athletic Football Club"` and resolve trailing periods in `findLemmaEntry`), eliminating the sole `junk_entry` / `FORM_OF_MISSING_TARGET` defect in the top 500.
4. **Order `senses` to demote letters, Athens suburbs, and archaic/literary homographs:** Demote `[character]` below `[article]`/`[intj]` on `#005 η` and `#075 α`, demote `[name]` `Elliniko` on `#360 ελληνικό`, prioritize `[noun]` over `[adj]` on `φίλε`/`φίλοι`/`μωρό`, and promote primary Modern Greek senses on `πρέπει`, `μέσα`, `παιδιά`, `χώρα`, `σειρά`, `πας`, and `αυτού`.
5. **Clean minor full-DB build artifacts:** Strip `U+2060` (`WORD JOINER`) in `etymology`, fix `{[παρ[εξετράπησαν]]}` and `[early]]` wiki markup leaks, drop `'—'` rows in `related_forms`, and filter mixed-script homoglyph typos (`βοηθούσαv`, `θαυμαστότatος`) and Morse/punctuation artifacts (`.-`, `,δ`).
