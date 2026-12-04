# German (`de`) Dictionary Quality Audit

- **Language:** German (`de`)
- **Release tag:** `dict-de-2026-11-15`
- **SHA-256:** `fb4a899e6b7f01b99c3eadeb7b88fa88db8b4ed61df641dd5ecc7c854d1c5054`
- **File size:** 147.14 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `344,769` entries · `731,024` senses · `586,599` inflections · `66,764` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-de.txt` (cutoff rank `R506`; all `500` resolved via `EXACT` match)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **44 / 500** | Distinct sampled entries with ≥1 defect (`5` overlap two categories) |
| **Sample defect rate** | **8.80%** (`8.8%`) | 95% Wilson CI: **[6.62%, 11.61%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **25 / 500** (`5.00%`) | Acronym/initialism/proper-noun hijacks, imperatives, deprecated spelling, minor homographs |
| 2. `wrong_pos` | **3 / 500** (`0.60%`) | Non-lexical `name` POS hijacking core function words (`oder`, `ja`, `ne`) |
| 3. `broken_lemma_or_inflection_link` | **21 / 500** (`4.20%`) | `er`/`sein` pronoun-table hijacks (`15`) + unranked `rowid` collisions (`die`, `andere(n)`, `hast`, `ins`, `strasse`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, boilerplate-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **99.0%** (`495 / 500`) | `495` exact hits, `0` inflection-only hits, `5` unresolved (`3` corpus noise, `2` dotless abbreviations) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `die` at `R1` through `#500` `dinge` at `R506`) in `de-top500.txt`, drawn from `scripts/coverage-corpus-de.txt` (4,975 lowercase alphabetic tokens `[a-zäöüß]+` from `wordfreq-de`), skipping the 5 unresolved raw tokens (`the`, `de`, `of`, `bzw`, `dr`). Every entry in the 500-entry sample resolved via `EXACT` match against `entries`.
- **Direct SQLite verification:** Every sampled entry was reviewed line-by-line, and all multi-POS entries, suspicious `S0` glosses, `form-of` targets, IPAs, `etymology` fields, `related_forms`, and all outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were inspected read-only against `/tmp/lector-dict-audit/dbs/dictionary-de.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`62` flagged):** Every one of the `62` flagged entries (`#010 den`, `#059 habe`, `#090 ihre`, `#096 geht`, `#125 kommt`, `#132 anderen`, etc.) plus unflagged `#445 rund` is a valid multi-row Wiktionary header (`"inflection of <lemma>:"` or `"round, rounded, similar as in English, especially:"`) immediately followed by `S1+` grammatical tags or sub-definitions under the same POS, with existing target lemmas (`0` colon defects).
  - **`FORM_OF_MISSING_TARGET` (`7` flagged):** `#052 zum`, `#066 zur`, `#086 vom`, `#110 beim` are valid multi-word contractions (`zu + dem`, `zu + der`, `von + dem`, `bei + dem`), `#142 jahre` is a regex false hit on `'plural of Jahr "years"'`, and `#390 usa` is a self-contained initialism definition (`initialism of the United States of America`). Only `#047 am` (`acronym of Anwendungsmanagement`) is defective—flagged for its acronym `S0` hijack, not as a dangling link.
  - **`FORM_OF_SELF_LOOP` (`1` flagged):** `#358 unternehmen` (`S0:[noun] gerund of unternehmen`) sits on the same folded key as `S4:[verb] to undertake`. It is flagged under Category 1 (`wrong_or_missing_first_sense`) because the circular gerund stub leads ahead of both `S1 [noun] business, enterprise, company` and `S4 [verb] to undertake`, not as a broken link.
  - **`wordfreq` tokenization artifacts & Swiss `ss` folding:** Twelve single-letter tokens (`#148 a`, `#167 s`, `#203 d`, `#224 m`, `#260 i`, `#263 e`, `#282 u`, `#296 b`, `#330 c`, `#341 n`, `#395 h`, `#438 r`) reflect corpus punctuation/hyphen splitting (`z.B.`, `d.h.`, `u.a.`, `e-mail`, `’s`, `’n`, `24h`, `m²`); none is a standalone German word, and all 12 `[character]` ordinal definitions are accurate (`#395 h` carries a mismatched homograph IPA noted under Structural Health). Likewise, `wordfreq-de` folds `ß` → `ss` on 6 sampled entries (`#162 weiss`, `#251 grosse`, `#252 grossen`, `#297 heisst`, `#349 ausserdem`, `#447 strasse`, `#496 schliesslich`); their `S0` Swiss/Liechtenstein spelling glosses accurately point to the standard `ß` lemmas (only `#447 strasse` fails on `inflections`).
  - **Valid polysemy & proper nouns excluded:** Genuine top-500 proper nouns (`#133 deutschland`, `#185 berlin`, `#390 usa`, `#399 münchen`, `#426 eu`, `#446 spd`, `#451 europa`, `#484 bayern`), valid dual-POS words whose `S0` is a common living modern sense (`#014 ein` `"one"` before `"a, an"`, `#032 aus` `"out"`, `#061 mehr` `"something more"`, `#065 mal` `"times"`, `#196 weg` `"away"`, `#220 recht` `"right"`, `#227 gleich` `"equal"`, `#250 paar` `"some, a few"`, `#271 meinen` `"to think"`, `#306 gehört` `hören` vs `gehören`, `#321 morgen` `"morning"`, `#344 eben` `"flat, smooth, even (of a surface)"`, `#346 glaube` `"belief, faith"`, `#470 bestimmt` `bestimmen`, `#490 laut` `"any sound"`), and valid colloquial clipping `#463 is` (`is'` → `ist`) were not penalized.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 25 / 500)

Zero entries have missing senses or empty glosses, and all 62 colon-header entries expand cleanly at `S1+`. However, **25 entries** fail at `sort_order = 0` because `sensesRanked = false` preserves Wiktionary alphabetical POS and etymology ordering, allowing case-folded acronyms/initialisms/proper names, a deprecated 1996 spelling, lowercase verb imperatives, and rare/archaic homographs to displace the core German meaning.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#017` | 17 | `im` | `[noun] initialism of Inoffizieller Mitarbeiter / Inoffizielle Mitarbeiterin...` (`S1` contraction `in + dem`) | `[contraction] contraction of in + dem; in the` |
| `#042` | 42 | `oder` | `[name] Oder (a major river in the Czech Republic, Poland and Germany)` (`S1 [conj] or`) | `[conj] or` |
| `#047` | 47 | `am` | `[noun] acronym of Anwendungsmanagement` (`S1` contraction `an + dem`) | `[contraction] contraction of an + dem` |
| `#060` | 60 | `ja` | `[name] initialism of Junge Alternative für Deutschland.` (`S1–S3 [adv]`, `S4 [intj] yes`) | `[intj] yes` / `[adv] indeed, of course` |
| `#118` | 118 | `soll` | `[noun] debit` (`S1` `kettle lake`; `S2` 1sg/3sg present of `sollen`) | `[verb] first/third-person singular present of sollen` |
| `#128` | 128 | `würde` | `[noun] dignity` (`S1` 1sg/3sg subjunctive II of `werden`) | `[verb] first/third-person singular subjunctive II of werden` |
| `#151` | 151 | `gerade` | `[adj] even` (unqualified parity sense ahead of `S1–S6 [adv] now/just`, `S7 [adj] straight`) | `[adv] now; just` / `[adj] straight` |
| `#177` | 177 | `wollen` | `[adj] wool; woolen, woollen` (`S1 [verb] to want; to wish; to desire`) | `[verb] to want; to wish; to desire` |
| `#184` | 184 | `tag` | `[verb] singular imperative of tagen` (`S1 [noun] day`) | `[noun] day` |
| `#208` | 208 | `gar` | `[adj] cooked, done (of food...)` (`S1` `refined`; `S2 [adv] at all; even`) | `[adv] at all; even` |
| `#258` | 260 | `fall` | `[verb] singular imperative of fallen` (`S1` 1sg of `fallen`; `S2` `fall`, `S5` `case`) | `[noun] case; fall, drop` |
| `#293` | 295 | `spiel` | `[verb] singular imperative of spielen` (`S1 [noun] a game`) | `[noun] a game` |
| `#305` | 307 | `dein` | `[pron] genitive singular of du` (archaic/poetic genitive ahead of `S1 [det] thy, your`) | `[det] your (singular familiar)` |
| `#311` | 313 | `ne` | `[name] ISO 3166-2:CH code of Neuenburg (canton)` (`S1 [particle] right?`, `S2 [intj] nee`, `S3 [article] 'ne`) | `[particle] right?` / `[intj] no` / `[article] a, an` |
| `#323` | 326 | `unser` | `[pron] genitive of wir` (archaic/poetic genitive ahead of `S1 [det] our`) | `[det] our` |
| `#358` | 362 | `unternehmen` | `[noun] gerund of unternehmen` (`S1 [noun] business, enterprise, company`; `S4 [verb] to undertake`) | `[noun] business, enterprise, company` or `[verb] to undertake` |
| `#360` | 364 | `würden` | `[noun] plural of Würde` (`S1` 1pl/3pl subjunctive II of `werden`) | `[verb] first/third-person plural subjunctive II of werden` |
| `#369` | 373 | `halt` | `[verb] singular imperative of halten` (`S1 [intj] stop!`; `S2 [adv] just, simply`) | `[adv]/[particle] just, simply` or `[intj] stop!` |
| `#391` | 395 | `abend` | `[adv] Formerly standard spelling of Abend which was deprecated in the spelling reform (Rechtschreibreform) of 1996.` (`S1 [noun] evening`) | `[noun] evening` |
| `#423` | 428 | `us` | `[noun] plural of u` (`S1 [name] synonym of USA`) | `[name] synonym of USA` |
| `#425` | 430 | `endlich` | `[adj] finite, limited` (`S1 [adv] eventually, at last, finally`) | `[adv] eventually, at last, finally` |
| `#448` | 453 | `bekannt` | `[verb] past participle of bekennen` (`bekennen` >5,000; `S1 [adj] known, familiar`) | `[adj] known, familiar` |
| `#454` | 459 | `los` | `[adj] alternative form of lose (“loose”)` (`S1–S6 [adv]/[intj] rid of; off, out; going on`) | `[adv] off, out; going on; rid of` |
| `#483` | 488 | `alte` | `[noun] female equivalent of Alter: old woman` (`S4 [adj] inflection of alt:`) | `[adj] inflection of alt:` (`old`) |
| `#488` | 493 | `film` | `[verb] singular imperative of filmen` (`S1` `thin layer`, `S2` `photographic film`, `S3` `motion picture`) | `[noun] motion picture / film` |

*(Downstream impact: Because `#177 wollen` leads with `wool; woolen` and `#184 tag` leads with `singular imperative of tagen`, lemma previews via `inflections` for `#106 will`, `#288 wollte`, and `#357 tage` also display the hijacking `S0` gloss. Similarly, `#017 im` and `#060 ja` surface the IPA of the hijacking initialisms `/iːˈɛm/` and `[jäː]` instead of `/ɪm/` and `/jaː/`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 3 / 500)

Three top-500 German function words receive a non-lexical `name` POS tag at `sort_order = 0` due to case-folding collisions with uppercase/Title-case proper nouns or initialisms. Zero entries in the sample (or DB) have `NULL`, empty, or invalid POS tags, and entries tagged `noun` for a hijacking acronym/initialism (`im`, `am`, `us`) or lexical POS matching a minor homograph (`soll`, `würde`, `wollen`, `tag`, `film`, etc.) are counted under Category 1 only per the POS rubric.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#042` | 42 | `oder` | `[name]` (`Oder (a major river in the Czech Republic, Poland and Germany)`) | `conj` |
| `#060` | 60 | `ja` | `[name]` (`initialism of Junge Alternative für Deutschland.`) | `intj` / `adv` |
| `#311` | 313 | `ne` | `[name]` (`ISO 3166-2:CH code of Neuenburg (canton)`) | `particle` / `intj` / `article` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 21 / 500)

There are `0` orphaned inflections, `0` inflections pointing to zero-sense lemmas, and `0` missing `form-of` targets on genuine inflections. However, **21 inflected or alternate-spelling surface forms** resolve to a wrong or unrelated winning `inflections` lemma when sorted by `(e.rank IS NULL), e.rank, i.rowid`:
- **Personal-pronoun declension-table collisions (`11`):** Wiktionary's full personal-pronoun paradigm template emits `inflections` rows from every pronoun lemma (`er`, `du`, `ich`, `wir`, `es`, `ihr`, `sie`, `uns`); because `er` precedes the others in `rowid` order, 11 non-`er` inflected/genitive pronoun forms link first to `er` (`[pron] he`).
- **Possessive `error-unrecognized-form` collisions on `sein` (`4`):** `sein` emits `error-unrecognized-form` possessive rows for `ihre`, `meine`, `unsere`, and `deine`, beating their true lemmas `ihr`, `mein`, `unser`, and `dein`.
- **Unranked `rowid` / boilerplate-stub / missing-link collisions (`6`):** `#001 die -> cia`, `#132 anderen -> ander`, `#159 andere -> ander`, `#160 hast -> hasten`, `#187 ins -> im`, and `#447 strasse -> strass`.

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `die` | `cia (canonical,feminine,neuter)` (`[name] CIA`) ahead of `der` (`rowid 2`) | `der` (`[article]`) |
| `#062` | 62 | `mir` | `er (dative,first-person,personal,pronoun,singular)` (`[pron] he`) ahead of `ich` | `ich` (`[pron] I`) |
| `#069` | 69 | `mich` | `er (accusative,first-person,personal,pronoun,singular)` (`[pron] he`) ahead of `ich` | `ich` (`[pron] I`) |
| `#083` | 83 | `uns` | `er (dative,first-person,personal,plural,pronoun)` (`[pron] he`) ahead of `wir` | `wir` (`[pron] we`) |
| `#090` | 90 | `ihre` | `sein (error-unrecognized-form,feminine,possessive,third-person)` (`[verb] to be`) ahead of `ihr` | `ihr` (`her` / `their`) |
| `#103` | 103 | `meine` | `sein (error-unrecognized-form,feminine,first-person,possessive)` (`[verb] to be`) ahead of `mein` | `mein` (`my`) |
| `#105` | 105 | `dir` | `er (dative,error-unrecognized-form,personal,pronoun,singular)` (`[pron] he`) ahead of `du` | `du` (`[pron] you`) |
| `#121` | 121 | `dich` | `er (accusative,error-unrecognized-form,personal,pronoun,singular)` (`[pron] he`) ahead of `du` | `du` (`[pron] you`) |
| `#132` | 132 | `anderen` | `ander (genitive,masculine,singular,...)` (`[adj] See anderer.` stub) ahead of `anderer` | `anderer` (`other, different`) |
| `#156` | 156 | `ihrer` | `er (feminine,genitive,personal,pronoun,singular,third-person)` (`[pron] he`) ahead of `sie`/`ihr` | `sie` / `ihr` |
| `#159` | 159 | `andere` | `ander (feminine,nominative,singular,...)` (`[adj] See anderer.` stub) ahead of `anderer` | `anderer` (`other, different`) |
| `#160` | 160 | `hast` | `hasten (imperative,second-person,singular)` (`[verb] to hurry, to rush`) ahead of `haben` | `haben` (`[verb] to have`) |
| `#165` | 165 | `ihnen` | `er (dative,personal,plural,pronoun,third-person)` (`[pron] he`) ahead of `sie` | `sie` (`they` / `she`) |
| `#175` | 175 | `euch` | `er (dative,error-unrecognized-form,personal,plural,pronoun)` (`[pron] he`) ahead of `ihr` | `ihr` (`you`, plural) |
| `#187` | 187 | `ins` | `im (accusative,neuter)` (`[noun] initialism of IM...` / `in + dem`) — sole `inflections` row | `in` + `das` (remove `ins -> im`) |
| `#213` | 213 | `unsere` | `sein (error-unrecognized-form,feminine,first-person,possessive)` (`[verb] to be`) ahead of `unser` | `unser` (`our`) |
| `#244` | 246 | `meiner` | `er (first-person,genitive,personal,pronoun,singular)` (`[pron] he`) ahead of `ich`/`mein` | `ich` / `mein` |
| `#247` | 249 | `deine` | `sein (error-unrecognized-form,feminine,possessive,second-person)` (`[verb] to be`) ahead of `dein` | `dein` (`your`) |
| `#305` | 307 | `dein` | `er (error-unrecognized-form,genitive,personal,pronoun,singular)` (`[pron] he`) ahead of `du` | `du` / `dein` |
| `#323` | 326 | `unser` | `er (first-person,genitive,personal,plural,pronoun)` (`[pron] he`) ahead of `wir` | `wir` / `unser` |
| `#447` | 452 | `strasse` | `strass (plural)` (`[noun] rhinestone, paste`) — `straße` missing from `inflections` | `straße` (`[noun] street; road`) |

*(Note: Note also that non-inflected base lemmas in the sample carry noisy incoming `inflections` rows—most visibly `#474 herr -> lady (masculine)`, `#050 haben -> raven (auxiliary)`, `#063 sein -> er`, `#092 gegen -> geg`, `#117 seit -> seid`, `#077 wieder -> widder`, `#028 so -> solothurn`, `#032 aus -> au`, `#064 vor -> für`, `#044 was -> etwas`, `#048 man -> mann`, `#124 heute -> heuen`, `#157 lassen -> lass`, `#168 mann -> männin`, `#197 wegen -> weg`, `#339 je -> jot`, `#404 erhalten -> erhalt`, `#485 bisschen -> biss`, `#499 buch -> buchen`, and base nominative pronouns `ich`/`du`/`er`/`es`/`sie`/`wir`/`ihr`/`mein -> er`/`du`—as well as `#093 seine`, `#171 seinen`, `#212 seinem` linking to `sein` [which legitimately includes `[det] his` at `S13`, though `S0` is verb `to be`], `#207 danke -> dank (dative,singular)` ahead of `danken`, `#257 einige -> einigen` ahead of `einig`, and `#005 das -> fbi` at `rowid 2` behind `die`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a valid German headword, inflection, proper name, abbreviation, or corpus-split German alphabet letter with valid English definitions.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All 500 sampled keys are NFC UTF-8, and zero sampled `word`, `ipa`, `etymology`, `senses.pos`, `senses.gloss`, or `inflections` rows contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, or stray control/invisible characters. *(Minor formatting whitespace collapses such as `der.` / `bor.` in `{{etymon}}` trees on `#333 haus`, `#399 münchen`, and `#479 politik`, and `47` concatenated/footnoted `related_forms` entries on `#147 dabei` such as `darandran1`, are recorded under Structural Health below.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-de.txt` (`4,975` lowercase `[a-zäöüß]+` tokens from `wordfreq-de`).
- **Raw top-500 coverage:** **99.0%** (`495 / 500` resolved via `EXACT` match; `0` via `INFL` or fallback).
- **Unresolved tokens (`5`):**
  1. `R218 the` — English definite article leak in `wordfreq-de`.
  2. `R241 de` — Web/URL TLD (`.de`) or Romance preposition leak in `wordfreq-de` (only prefix `de-` exists in `entries`).
  3. `R315 of` — English preposition leak in `wordfreq-de`.
  4. `R328 bzw` — Genuine German abbreviation (*beziehungsweise*), unresolved only because `entries` stores punctuated `bzw.` (`[adv] abbreviation of beziehungsweise`).
  5. `R420 dr` — Genuine German title abbreviation (*Doktor*), unresolved only because `entries` stores punctuated `dr.` (`[noun] abbreviation of Doktor`).
- **Estimates:** `raw_unresolved = 5`, `genuine_missing_estimate = 2` (dotless `bzw`, `dr`), `agglutinative_or_clitic_estimate = 0`.
- **Sample IPA gaps & mismatches:** `27 / 500` (`5.4%`) sampled entries lack `ipa` (mostly inflected forms and Swiss `ss` variants like `grosse`, `grossen`, `heisst`, `weiss`, `ausserdem`, `schliesslich`, plus `darf`, `deutlich`, `pro`, `is`, `us`). Additionally, `#395 h` ships `/uːɐ̯/` (from `S2 hour` / `Uhr`) instead of `/haː/`, while `#017 im` (`/iːˈɛm/`) and `#060 ja` (`[jäː]`) carry minority-sense pronunciations.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `344,769` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` inflections pointing to zero-sense entries, and `0` self-loop `inflections`.
- **Inflection metadata & tag health (`586,599` rows):**
  - `173,977` metadata rows (`83,269` `table-tags` + `90,708` `inflection-template`, filtered at query time).
  - `146` `error-unrecognized-form` rows (including `58` bare `error-unrecognized-form` on pronominal adverbs like `damit -> mit` and `88` personal/possessive pronoun rows causing `ihre`/`meine`/`unsere`/`deine -> sein`), `43` `error-unknown-tag` rows, `1` bare `form` row, and `86` `canonical` rows (including `die -> cia` and `das -> fbi`).
- **IPA sparsity outside top 500:** `269,581 / 344,769` (`78.19%`) entries DB-wide have `NULL`/empty `ipa` (predominantly inflected forms).
- **Full-DB encoding & markup scan (none in top-500 sample):**
  - `entries.etymology:control_or_invisible`: `10` rows (`U+00AD` soft hyphen in `fasson` and `U+200B`/`U+200E`/invisible chars in `vau`, `türkei`, `tanne`, `schach`, `sevilla`, `schachmatt`, `samarkand`, `moschus`, `kappadozien`).
  - `inflections.form:control_or_invisible`: `14` rows (`U+00AD` soft hyphens such as `fa­çon -> fasson`, `dar­zu -> dazu`).
  - `entries.etymology:wiki_markup`: `1` row (`baldrian`); `senses.gloss:wiki_markup`: `1` row (`draufschlagen`: `to [[mark up (a price)`).
- **Full-DB junk / extraction noise (none in top-500 sample):**
  - `entries.non_target_script`: `1,714` rows (mainly valid abbreviations with periods like `st.`, `etc.`, `ca.`, `v.` and alphanumeric names like `area 51`).
  - `entries.punct_or_digit_only`: `78` rows (`1`, `100`, `!`, `–`, `*`, `@`, `☉`).
  - `senses.stub_lt2`: `30` rows (single-letter glosses `a: "A"`..`z: "Z"`).
  - `senses.boilerplate`: `10` rows (`ander: See anderer.`, `haupt: see haupt-`, `kunde: see -kunde`, `veraltet: deprecated`, `tag: see Tage for plural-only senses`, `über kreuz liegen: See über Kreuz.`, plus 4 legitimate `"see you ..."` / `"see also"` phrases).
  - `related_forms` table-extraction artifacts: `104` rows DB-wide with concatenated table text and trailing footnote digits (`duzen` and `#147 dabei`, e.g., `darandran1`, `weswegendeswegendessentwegen2dere(n)twegen2`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-de.txt` and rank `senses` (fixes all 25 Category 1 & 3 Category 2 defects):**
   - Demote uppercase-folded initialisms/acronyms/ISO codes (`im`, `am`, `ja`, `ne`), proper nouns (`oder`), deprecated 1996 spellings (`abend`), lowercase verb imperatives (`tag`, `fall`, `spiel`, `halt`, `film`), circular gerund stubs (`unternehmen`), and rare noun/adjective/participle homographs (`soll`, `würde`, `würden`, `wollen`, `gerade`, `gar`, `dein`, `unser`, `endlich`, `bekannt`, `los`, `alte`, `us`) below dominant modern senses.
   - Populating `entries.rank` also fixes unranked `rowid` inflection tie-breaks (`#001 die -> der` over `cia`, `#160 hast -> haben` over `hasten`, `#132 anderen` / `#159 andere -> anderer` over `ander`, and base-lemma noise like `haben -> raven` and `gegen -> geg`).
2. **Fix German Wiktionary `inflections` extraction in `scripts/build-dictionary.ts` (eliminates remaining Category 3 defects):**
   - Stop emitting cross-paradigm `inflections` rows from personal-pronoun tables across distinct pronouns (so `mir`/`mich` only map to `ich`, `dir`/`dich`/`dein` to `du`, `uns`/`unser` to `wir`, `euch` to `ihr`, `ihnen`/`ihrer` to `sie`), and drop `error-unrecognized-form` possessive rows (`ihre`/`meine`/`unsere`/`deine -> sein`).
   - Filter `canonical` gender-article rows (`die -> cia`, `das -> fbi`), `masculine` gender-equivalent links (`herr -> lady`, `mann -> männin`), and `ins -> im`; emit `alternative` `inflections` links from `ß` lemmas to their Swiss/Liechtenstein `ss` equivalents (`straße -> strasse`), matching `weiß -> weiss`.
3. **Add dotless abbreviation aliases and clean minor extraction artifacts:**
   - Support periodless lookup/aliases for top-500 German abbreviations (`bzw` → `bzw.`, `dr` → `dr.`).
   - Strip `U+00AD` and stray invisible format chars from `entries.etymology` and `inflections.form`, fix the unclosed `[[` in `draufschlagen`, drop concatenated footnote-digit rows in `related_forms` (`dabei`, `duzen`), and ensure `#395 h` keeps `/haː/` rather than `/uːɐ̯/`.
