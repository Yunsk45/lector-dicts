# Russian (`ru`) Dictionary Quality Audit

- **Language:** Russian (`ru`)
- **Release tag:** `dict-ru-2026-11-13`
- **SHA-256:** `cbb838f16eb4a0f27a56b4dd12e2ebe3ad1408b6447bdbd9c5e5e1662acee93c`
- **File size:** 244.79 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `427,455` entries · `508,518` senses · `1,000,100` inflections · `86,746` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-ru.txt` (cutoff rank `R503`; `499` resolved via `EXACT` match and `1` via `INFL`: `#246 российский` from `российской` at `R247`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **44 / 500** | Distinct sampled entries with ≥1 defect (`11` overlap Cat 1+2; `2` overlap Cat 1+3) |
| **Sample defect rate** | **8.80%** (`8.8%`) | 95% Wilson CI: **[6.62%, 11.61%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **24 / 500** (`4.80%`) | Letter-name/proper-noun hijacks, `[with case]` headers, `ё`/`е` & homograph overrides, wrong letter ordinal |
| 2. `wrong_pos` | **11 / 500** (`2.20%`) | Non-lexical `character` (`в`, `и`, `с`, `я`, `а`, `о`, `к`, `у`, `б`, `ж`) or `name` (`по`) POS on core function words |
| 3. `broken_lemma_or_inflection_link` | **22 / 500** (`4.40%`) | `я` pronoun-table hijacks (`18`) + unranked/homograph collisions (`лет`, `тем`, `нем`) + missing `стать pf` target (`стали`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, boilerplate-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **99.4%** (`497 / 500`) | `496` exact hits, `1` inflection hit (`российской`), `3` unresolved (`2` missing abbreviations, `1` hyphen-split particle) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `в` at `R1` through `#500` `дети` at `R503`) in `/tmp/lector-dict-audit/bundles/ru-top500.txt`, drawn sequentially from `scripts/coverage-corpus-ru.txt` (`4,927` lowercase Cyrillic `[а-яё]+` tokens from `wordfreq-ru`), skipping the `3` unresolved raw tokens (`R214 нибудь`, `R386 млн`, `R406 тыс`). `499` entries resolved via `EXACT` match and `1` via `INFL` (`#246 R247` `российской` → `российский`).
- **Direct SQLite verification:** Every sampled entry was inspected line-by-line, and all multi-POS entries, bare preposition headers, `ё`/`е` pairs, `form-of` targets, IPAs, `etymology` fields, `related_forms`, and all outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were verified read-only against `/tmp/lector-dict-audit/dbs/dictionary-ru.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`60` flagged):** All `60` flagged entries (`#072 того`, `#074 этого`, `#089 которые`, `#096 всех`, `#100 всего`, `#112 тем`, `#113 эти`, etc.) plus unflagged `#022 от`, `#023 все` (`S1`), `#056 были` (`S1`), `#108 области`, `#114 жизни`, `#195 деньги` (`S1`), `#290 новые`, `#294 новости` (`S1`), `#370 типа` (`S1`), `#484 пути`, and `#489 данные` (`S1`) are valid multi-row Wiktionary headers (`"inflection of <lemma>:"` or `"from, away from, of, with (in the following senses):"`) immediately followed by grammatical tags or sub-senses under the same POS with existing target lemmas (`0` colon defects).
  - **`LETTER_OR_CHAR_S0` (`21` flagged):** Divided strictly between **real standalone Russian words** (`10`: `#001 в`, `#002 и`, `#005 с`, `#007 я`, `#009 а`, `#015 о`, `#016 к`, `#019 у`, plus standalone apocopic particles `#285 б` = *бы* and `#413 ж` = *же*, both listed in `languages/ru/manifest.ts` `avoidWords`)—which **are** flagged—and **corpus punctuation/hyphen splits** (`11`: `#079 г` from `г.`, `#094 м` from `м`/`м.`, `#130 п` from `п.`, `#176 н` from `н.э.`, `#220 е` from `т.е.`, `#272 т` from `т.е.`/`т.д.`/`т.п.`, `#283 х` from `х/ф`/`X`, `#321 д` from `д.`/`т.д.`, `#354 й` from `1-й`/`2-й`, `#403 р` from `р.`, `#420 л` from `л.`). Those `11` are not standalone Russian words; only `#283 х` is flagged due to its factually wrong `S0` letter ordinal (`22nd` instead of `23rd`).
  - **`PROPER_NOUN_S0` (`8` flagged) & `ABBREV_S0` (`2` flagged):** `#008 по` (`[name] Po (a river in Italy)`) is a clear proper-noun hijack on the #8 Russian preposition and is flagged; the remaining `7` (`#068 россии`, `#106 сша`, `#192 украины`, `#216 ссср`, `#222 россия`, `#250 москве`, `#267 рф`) are genuine top-500 country/city proper names and initialisms (`USA`, `USSR`, `RF`) and are excluded.
  - **`FORM_OF_SELF_LOOP` (`1` flagged):** `#052 может` (`S0:[adv] ellipsis of мо́жет быть: maybe`) triggers a false self-loop hit because naive token extraction takes the first word `может` of `может быть`. It is flagged under Category 1 because the colloquial ellipsis precedes the core modal verb `мочь` (`S1`), not as a broken link.
  - **`FORM_OF_MISSING_TARGET` (`1` flagged):** `#282 стали` (`S0:"plural past indicative of стать pf (statʹ)"`) genuinely breaks target extraction in both `extract.ts` and `ReaderApp`'s `parseFormOfGloss()` (`target = "стать pf"`) and is flagged under Category 3.
  - **`wordfreq` hyphen-split & `ё`/`е` folding notes:** Tokenization of Russian hyphenated ordinals (`1-го`, `2-го`) puts `#320 го` (`R321`) into the top 500; its standalone entry (`[noun] go (board game)`) is valid. Standard Russian `ё`→`е` spelling (`#037 еще`, `#061 ее`, `#281 нее`, `#325 свое`, `#419 идет`, `#023 все`, `#062 чем`) resolves cleanly except on `#479 нем` (`немой` beating `нём`).
  - **Valid lexical polysemy excluded:** Common dual-sense Russian words where `S0` is itself a genuinely high-frequency everyday word—`#048 есть` (`to eat` before `inflection of быть` / `there is`), `#232 стоит` (`стоить` `costs` vs `стоять` `stands`), `#299 мир` (`peace` before `world`), `#370 типа` (`like, sort of` before `тип`), and `#476 долго` (`short neuter adj of долгий` before `adv` `for a long time`), plus `#153 является` (whose `form-of` `S0` accurately targets `являться`, though `являться` itself leads with `to report (in person)` ahead of `to be`)—are not counted as defects.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 24 / 500)

Zero entries have missing senses or empty glosses, and all `60` colon-header inflection entries expand cleanly at `S1+`. However, **24 entries** fail at `sort_order = 0` because `ranked_entries = 0` (`sensesRanked = false`) preserves Wiktionary's unranked section/POS order and bare parent-bullet tags:

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `в` | `[character] The third letter of the Russian alphabet, called вэ (vɛ)...` (`S1` bare `[with prepositional]`; `in, at, on` at `S2`) | `[prep]` `in, at, on; to, into` |
| `#002` | 2 | `и` | `[character] The tenth letter of the Russian alphabet, called и (i)...` (`S1` letter name; `and` at `S2`) | `[conj]` `and` |
| `#003` | 3 | `на` | `[prep] [with accusative]` (untranslated case-government header with no English gloss; `onto, on` at `S1`) | `[prep]` `on, onto, upon, at, to` |
| `#005` | 5 | `с` | `[character] The nineteenth letter of the Russian alphabet, called эс (es)...` (`S1` `[with instrumental]`; `with` at `S2`) | `[prep]` `with; from, off` |
| `#007` | 7 | `я` | `[character] The thirty-third letter of the Russian alphabet, called я (ja)...` (`S1` letter name; `I` at `S2`) | `[pron]` `I (first-person singular subject pronoun)` |
| `#008` | 8 | `по` | `[name] Po (a river in Italy)` (`S1` Poe surname; `S2` `[with dative]`; `S3+` `[prep]`) | `[prep]` `along, across, on, by, according to` |
| `#009` | 9 | `а` | `[character] The first letter of the Russian alphabet, called а (a)...` (`S1–S5` letter/sound names; `but, and` at `S6`) | `[conj]` `but, and, while` |
| `#013` | 13 | `за` | `[prep] [with accusative]` (untranslated case-government header with no English gloss; `to` at `S1`, `for` at `S4`, `behind` at `S9`) | `[prep]` `for, behind, beyond, after, to` |
| `#015` | 15 | `о` | `[character] The sixteenth letter of the Russian alphabet, called о (o)...` (`S1–S3` letter/oh; `S4` `[with prepositional]`; `about, of, on` at `S5`) | `[prep]` `about, of, on` |
| `#016` | 16 | `к` | `[character] The twelfth letter of the Russian alphabet, called ка (ka)...` (`to, toward` at `S1`) | `[prep]` `to, toward` |
| `#019` | 19 | `у` | `[character] The twenty-first letter of the Russian alphabet, called у (u)...` (`S1–S3` letter/Wu; `at, by, near` at `S4`) | `[prep]` `at, by, near; in the possession of` |
| `#052` | 52 | `может` | `[adv] ellipsis of мо́жет быть (móžet bytʹ): maybe, perhaps, possibly` (`3sg present of мочь` at `S1`) | `[verb]` `third-person singular present indicative imperfective of мочь` (`can, may`) |
| `#065` | 65 | `под` | `[prep] [with accusative]` (untranslated case-government header with no English gloss; `under, below, beneath` at `S1`) | `[prep]` `under, below, beneath` |
| `#077` | 77 | `том` | `[noun] volume (of a book, magazine or disk)` (demonstrative prepositional of `тот` at `S1–S3`) | `[det]` / `[pron]` `masculine/neuter prepositional singular of тот` (`that`) |
| `#083` | 83 | `лет` | `[noun] genitive plural of ле́то (léto)` (`summer`, `R2914`; `genitive plural of год` at `S1`) | `[noun]` `genitive plural of год` (`year`, `R125`) |
| `#086` | 86 | `об` | `[prep] [with prepositional]` (untranslated case-government header with no English gloss; `about, of, on` at `S1`) | `[prep]` `about, of, on` |
| `#283` | 284 | `х` | `[character] The twenty-second letter of the Russian alphabet...` (factually wrong ordinal; `ф` is `22nd`, `S1` is `23rd`) | `[character]` `The twenty-third letter of the Russian alphabet...` |
| `#285` | 286 | `б` | `[character] The second letter of the Russian alphabet, called бэ (bɛ)...` (`S1:[particle] alternative form of бы`) | `[particle]` `alternative form of бы (by)` |
| `#324` | 325 | `права` | `[noun] ellipsis of води́тельские права́: driver's license` (`rights/law` of `право` at `S1–S3`; `right/correct` of `правый` at `S4`) | `[noun]` `nominative/accusative plural & genitive singular of пра́во` (`rights, law`) |
| `#392` | 394 | `стать` | `[verb] to stand (in a certain location or near someone or something)` (`to begin` at `S1`, `to become` at `S4`) | `[verb]` `to become, to get, to grow` (or `to begin`) |
| `#413` | 416 | `ж` | `[character] The eighth letter of the Russian alphabet, called же (že)...` (`S1:[particle] apocopic form of же`) | `[particle]` `apocopic form of же (že)` |
| `#435` | 438 | `первого` | `[noun] genitive singular of пе́рвое` (`the first thing; starter course`, `R687`; omits `пе́рвый` altogether) | `[adj]` `genitive/animate accusative masculine/neuter singular of пе́рвый` (`first`, `R177`) |
| `#479` | 482 | `нем` | `[adj] short masculine singular of немо́й (nemój)` (`dumb, mute`; `S1` `alternative spelling of нём`) | `[pron]` `alternative spelling of нём (njom)` (`prepositional of он`) |
| `#497` | 500 | `благодаря` | `[verb] present adverbial imperfective participle of благодари́ть` (`thanking`; `S1:[prep] thanks to, owing to, due to`) | `[prep]` `thanks to, owing to, due to` |

*(Downstream impact: Because `#001 в`, `#005 с`, `#007 я`, `#015 о`, `#016 к`, and `#392 стать` open with `[character]` or `"to stand"`, lemma previews via `inflections` / `form-of` resolution for `#034 мне`, `#035 меня`, `#385 мной`, `#050 во`, `#057 со`, `#378 ко`, `#086 об`, `#174 стал`, `#282 стали`, `#347 стала`, and `#369 стало` also surface letter names or `"to stand"`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 11 / 500)

Eleven top-500 Russian function words receive a non-lexical `S0.pos` (`character` or `name`) due to Cyrillic letter entries or Title-case proper names sorting ahead of core prepositions, conjunctions, pronouns, and particles. Zero entries in the sample (or full DB) have `NULL`, empty, or invalid POS tags, and entries with valid lexical POS tags matching a hijacking lexical `S0` homograph (`может`, `том`, `лет`, `права`, `первого`, `нем`, `благодаря`) are counted under Category 1 only per the POS rubric.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `в` | `character` (`The third letter of the Russian alphabet...`) | `prep` |
| `#002` | 2 | `и` | `character` (`The tenth letter of the Russian alphabet...`) | `conj` |
| `#005` | 5 | `с` | `character` (`The nineteenth letter of the Russian alphabet...`) | `prep` |
| `#007` | 7 | `я` | `character` (`The thirty-third letter of the Russian alphabet...`) | `pron` |
| `#008` | 8 | `по` | `name` (`Po (a river in Italy)`) | `prep` |
| `#009` | 9 | `а` | `character` (`The first letter of the Russian alphabet...`) | `conj` |
| `#015` | 15 | `о` | `character` (`The sixteenth letter of the Russian alphabet...`) | `prep` |
| `#016` | 16 | `к` | `character` (`The twelfth letter of the Russian alphabet...`) | `prep` |
| `#019` | 19 | `у` | `character` (`The twenty-first letter of the Russian alphabet...`) | `prep` |
| `#285` | 286 | `б` | `character` (`The second letter of the Russian alphabet...`) | `particle` |
| `#413` | 416 | `ж` | `character` (`The eighth letter of the Russian alphabet...`) | `particle` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 22 / 500)

There are `0` orphaned `inflections` rows and `0` `inflections` rows pointing to zero-sense entries in the sample (and full DB). However, **22 sampled inflected entries** suffer from broken lemma or `inflections` resolution:
- **Personal-pronoun declension-table collisions on `я` (`18`):** Russian Wiktionary's `{{ru-personal pronouns}}` template dumps the full 33-form pronoun paradigm into `inflections` under every pronoun headword (`я`, `он`, `она`, `оно`, `мы`, `вы`, `они`, `себя`, `её`, etc.). With `entries.rank = NULL`, `я` sits earliest in `rowid` order and wins `selectInflectionLemma` ahead of `он`/`она`/`они`/`мы`/`вы`/`ты`/`себя` on all `18` non-1sg oblique/genitive-possessive pronouns.
- **Unranked `rowid` / `ё`-folding homograph collisions (`3`):** `#083 лет -> лето` (before `год`), `#112 тем -> тема` / `тьма` (before `тот`), and `#479 нем -> немой` (before `нём`).
- **Missing `form-of` target (`1`):** `#282 стали` (`S0` `"plural past indicative of стать pf (statʹ)"`) emits inline aspect tag `pf`, causing target lookup for `"стать pf"` to fail.

| #Index | Corpus Rank | Word | Actual Winning Link | Expected Lemma |
| --- | ---: | --- | --- | --- |
| `#020` | 20 | `его` | `inflections rowid 1 -> я` (`genitive,masculine,neuter,...,third-person`) | `он` / `оно` (`[pron]`) |
| `#040` | 40 | `их` | `inflections rowid 1 -> я` (`genitive,personal,pronoun,third-person`) | `они` (`[pron]`) |
| `#067` | 67 | `вас` | `inflections rowid 1 -> я` (`genitive,personal,pronoun,second-person`) | `вы` (`[pron]`) |
| `#083` | 83 | `лет` | `inflections rowid 1 -> лето` (`[noun] summer`, `R2914`) ahead of `год` | `год` (`[noun] year`, `R125`) |
| `#084` | 84 | `нас` | `inflections rowid 1 -> я` (`first-person,genitive,personal,pronoun`) | `мы` (`[pron]`) |
| `#098` | 98 | `тебя` | `inflections rowid 1 -> я` (`genitive,personal,pronoun,second-person`) | `ты` (`[pron]`) |
| `#104` | 104 | `ему` | `inflections rowid 1 -> я` (`dative,masculine,neuter,...,third-person`) | `он` / `оно` (`[pron]`) |
| `#105` | 105 | `них` | `inflections rowid 1 -> я` (`genitive,personal,pronoun,third-person`) | `они` (`[pron]`) |
| `#112` | 112 | `тем` | `inflections rowid 1 -> тема` (`theme`, `R2026`), `rowid 2 -> тьма` (`darkness`) | `тот` (`[det] that`, `R164`) |
| `#115` | 115 | `им` | `inflections rowid 1 -> я` (`dative,personal,pronoun,third-person`) | `он` / `они` (`[pron]`) |
| `#122` | 122 | `себе` | `inflections rowid 1 -> я` (`dative,personal,pronoun,reflexive`) | `себя` (`[pron]`) |
| `#124` | 124 | `тебе` | `inflections rowid 1 -> я` (`dative,personal,pronoun,second-person`) | `ты` (`[pron]`) |
| `#137` | 137 | `её` | `inflections rowid 1 -> я` (`feminine,genitive,...,third-person`) ahead of `она` | `она` (`[pron]`) |
| `#139` | 139 | `нам` | `inflections rowid 1 -> я` (`dative,first-person,personal,pronoun`) | `мы` (`[pron]`) |
| `#145` | 145 | `вам` | `inflections rowid 1 -> я` (`dative,personal,pronoun,second-person`) | `вы` (`[pron]`) |
| `#226` | 227 | `ней` | `inflections rowid 1 -> я` (`dative,feminine,...,third-person`) ahead of `она` | `она` (`[pron]`) |
| `#227` | 228 | `ним` | `inflections rowid 1 -> я` (`dative,personal,pronoun,third-person`) | `он` / `они` (`[pron]`) |
| `#235` | 236 | `ей` | `inflections rowid 1 -> я` (`dative,feminine,...,third-person`) ahead of `она` | `она` (`[pron]`) |
| `#264` | 265 | `собой` | `inflections rowid 1 -> я` (`instrumental,personal,pronoun,reflexive`) | `себя` (`[pron]`) |
| `#282` | 283 | `стали` | `S0` form-of target `"стать pf"` missing in `entries` (aspect marker `pf` unstripped) | `стать` (`[verb]`) |
| `#479` | 482 | `нем` | `inflections rowid 1 -> немой` (`[adj] dumb, mute`) ahead of `нём` (`rowid 2`) | `нём` (`[pron]`) / `он` |
| `#480` | 483 | `ними` | `inflections rowid 1 -> я` (`instrumental,personal,pronoun,third-person`) | `они` (`[pron]`) |

*(Note: Non-inflected base lemmas and citation pronouns in the top 500 also carry noisy incoming `inflections` rows masked at runtime by `EXACT` match—including base pronouns `#021 он`, `#026 мы`, `#028 ты`, `#041 они`, `#049 она`, `#051 вы`, `#090 себя`, `#255 оно -> я`; imperatives/participles `#014 для -> длить`, `#042 при -> переть`, `#110 день -> деть`, `#146 мой -> мыть`, `#159 дело -> деть`, `#169 три -> тереть`, `#179 хотя -> хотѣть` [Pre-1918], `#199 почти -> почтить`, `#287 весь -> весить`, `#402 пять -> пятить`; spurious noun inflections `#006 что -> дело в том, что`, `#010 как`/`#162 какой -> кака` ["poo"], `#024 так`/`#123 такой -> така` ["taka"], `#036 уже -> уж`, `#053 после -> посол`, `#134 тут -> тута`, `#149 потом -> пот`, `#344 рядом -> ряд`, `#411 роль -> рол`; and gender/plural links `#088 человек -> люди`, `#249 друг -> подруга`, `#361 александр -> александра`, `#246 российский -> россия`, `#373 впервые -> первой`, `#472 право -> правый`. Likewise, `#066 этом`, `#074 этого`, `#223 этим`, and `#329 этому` resolve `rowid 1` to `это` ahead of `этот` (`rowid 2`), while `#034 мне`, `#035 меня`, and `#385 мной` validly link to `я`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token corresponds to a real Russian word, inflected form, proper name/abbreviation (`рф`, `сша`, `ссср`, `см`), corpus-split Russian alphabet letter, or valid noun entry (`го`), with zero non-word artifacts, foreign-language leaks, boilerplate-only entries, or garbage IPA strings.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled keys are NFC UTF-8, and zero sampled `word`, `ipa`, `etymology`, `senses.pos`, `senses.gloss`, `inflections`, or `related_forms` fields contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, mixed Cyrillic/Latin homoglyphs, or stray control/invisible characters. *(Three sampled etymologies—`#001 в`, `#042 при`, `#222 россия`—contain minor `{{etymon}}` tree spacing collapses such as `*h₁énder.` and `North Germanicbor.`, noted under Structural Health.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-ru.txt` (`4,927` lowercase Cyrillic `[а-яё]+` tokens from `wordfreq-ru`).
- **Raw top-500 coverage:** **99.4%** (`497 / 500` resolved: `496` `EXACT` headword hits, `1` `INFL` hit [`R247 российской → российский`], `0` fallback hits).
- **Unresolved tokens (`3`):**
  1. `R214 нибудь` — Hyphen-split indefinite particle from `что-нибудь`, `кто-нибудь`, `где-нибудь`, `как-нибудь` (`entries` stores `-нибудь` with a leading hyphen plus full compound pronouns).
  2. `R386 млн` — Genuine missing high-frequency Russian abbreviation (*миллион / миллионов*, conventionally written without a period; neither `млн` nor `млн.` exists in `entries`).
  3. `R406 тыс` — Genuine missing high-frequency Russian abbreviation (*тысяча / тысяч*; neither `тыс` nor `тыс.` exists in `entries`).
- **Estimates:** `raw_unresolved = 3`, `genuine_missing_estimate = 2` (`млн`, `тыс`), `agglutinative_or_clitic_estimate = 1` (`нибудь`).
- **Sample IPA coverage & anomalies:** `488 / 500` (`97.6%`) have `ipa`; `12` entries lack `ipa` (`#037 еще`, `#061 ее`, `#089 которые`, `#152 которых`, `#172 которая`, `#175 которой`, `#205 которого`, `#220 е`, `#280 которое`, `#281 нее`, `#325 свое`, `#419 идет`). Additionally, `#079 г` ships `ipa=[v]` (the genitive `-ого` phonetic reading rather than `[ɡɛ]`/`[ɡ]`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `427,455` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, and `0` `inflections` pointing to zero-sense entries.
- **Inflection metadata & tag health (`1,000,100` rows):**
  - `0` `table-tags` or `inflection-template` rows, `62` self-loop `inflections` rows (primarily `ё`→`е` folding on `alternative` forms like `маневр -> маневр`, `желчный -> желчный`), `148` `error-unrecognized-form` rows, `614` `error-unknown-tag` rows, `49,127` `form`-containing rows (`17` bare `form`), `192` `canonical` rows (`120` exact), and `6,175` `alternative` rows.
- **IPA coverage DB-wide:** Only `3,108 / 427,455` (`0.73%`) entries across the entire DB lack `ipa`—exceptionally complete for a 427k-entry dictionary.
- **Full-DB encoding & markup scan (none in top-500 sample):**
  - `entries.etymology:control_or_invisible`: `23` entries (`57` invisible `U+2060` Word Joiner characters around `/⁠...⁠/` transcriptions in entries like `слон`, `армения`, `янгон`, `рангун`); `187` entries contain `{{etymon}}` `Etymology tree` blocks with minor concatenated `der.`/`bor.` strings.
  - `entries.word:mixed_script`: `116` entries (`о/\`period\``, `витамин b2`, `u-кварк`..`t-кварк`).
  - `inflections.form:mixed_script`: `204` rows (homoglyph Latin `i`/`e` in forms like `человѣческiй -> человеческий`, `лeнин -> ленин`); `inflections.lemma:mixed_script`: `153` rows (`о/. -> о/\`period\``, `u-кварка -> u-кварк`); `inflections.form:control_or_invisible`: `2` rows (`U+00AD` soft hyphen in `ноу­хау`, `певек­ский`).
  - `senses.gloss` and `entries.ipa`: `0` encoding issues DB-wide.
- **Full-DB junk / extraction noise (none in top-500 sample):**
  - `entries.non_target_script`: `574` entries (mostly punctuated abbreviations like `уст.`, `напр.`, `г.`, `б.`, `в.` and Latin symbols `v`, `z`).
  - `entries.punct_or_digit_only`: `13` entries (`№`, `—`, `×`, `@`, `)`, `№№`, `◌`, `200`, `300`, `„ “`).
  - `senses.stub_lt2`: `6` rows (`@: "@"`, `до: "C"`, `фа: "F"`, `соль: "G"`, `ваш покорный слуга: "I"`, `свинский: "…"`).
  - `senses.boilerplate`: `10` rows (`6` bare `see ...` stubs like `бухма: see брюква.`, `курс: See в курсе`, `симпотный: See симпатичный.` plus `4` valid `"see you ..."` phrases).
  - `related_forms` comma-split artifacts: `110` rows contain digits (including broken parenthetical splits on `#126 два` such as `двухтысячный (1` / `2000)` and `двухсотый (1` / `200)`), and `1` row has `related_word = '—'`.

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-ru.txt` and rank `senses` (resolves all 24 Category 1 & 11 Category 2 defects):**
   - Rank closed-class grammatical POS (`prep`, `conj`, `pron`, `particle`, `det`) and core lexical senses ahead of `character` definitions (`в`, `и`, `с`, `я`, `а`, `о`, `к`, `у`, `б`, `ж`), case-folded `[name]` homographs (`по`), colloquial ellipses (`может`, `права`), verbal participles (`благодаря`), and narrow noun/adjective homographs (`том`, `лет`, `нем`, `стать`).
   - Strip or merge bare Wiktionary case-government parent headers (`[with accusative]`, `[with prepositional]`, `[with dative]`, `[with instrumental]`, `[with genitive]`) into their child English glosses so `#003 на`, `#013 за`, `#065 под`, and `#086 об` (and `в`/`с`/`по`/`о`) open with substantive English translations.
   - Add the missing ordinal inflection sense for `пе́рвый` onto `#435 первого`, fix the `S0` ordinal on `#283 х` (`23rd` rather than `22nd`), and prefer `[ɡɛ]`/`[ɡ]` over `[v]` on `#079 г`.
2. **Fix Russian `inflections` & `form-of` extraction in `scripts/build-dictionary.ts` / `ReaderApp` (resolves all 22 Category 3 defects):**
   - Stop emitting cross-person/cross-lemma rows from `{{ru-personal pronouns}}` paradigm tables so `я` no longer captures all 18 non-1sg pronoun forms (`его`, `их`, `вас`, `нас`, `тебя`, `ему`, `них`, `им`, `себе`, `тебе`, `её`, `нам`, `вам`, `ней`, `ним`, `ей`, `собой`, `ними`) or base citation pronouns.
   - Populating `entries.rank` fixes `лет -> год` (over `лето`), `тем -> тот` (over `тема`/`тьма`), and `нем -> нём` (over `немой`).
   - Strip inline aspect markers (`pf`, `impf`) after the target lemma in `form-of` glosses (or in `parseFormOfGloss()`) so `#282 стали` (`"... of стать pf (statʹ)"`) resolves cleanly to `стать`.
3. **Close top-500 abbreviation gaps and strip minor DB artifacts:**
   - Add entries or curated aliases for missing abbreviations `млн` (*миллион*) and `тыс` (*тысяча*), and strip `U+2060`/`U+00AD`, mixed-script Latin homoglyph forms (`человѣческiй`, `лeнин`), and `62` `ё`-folded self-loops (`маневр -> маневр`).
