# Ukrainian (`uk`) Dictionary Quality Audit

- **Language:** Ukrainian (`uk`)
- **Release tag:** `dict-uk-2026-11-13`
- **SHA-256:** `5ab585bbd407474749e481600f7710cae886ef9202f44e9d54a337c622f0c374`
- **File size:** `69.68 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Ukrainian.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `55,652` entries · `85,271` senses · `355,623` inflections · `20,688` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-uk.txt` (cutoff rank `R505`: `496` `EXACT` hits + `4` unique `INFL` hits `#249 хоч`, `#298 чин`, `#453 сайт`, `#483 випадок`, skipping `3` unresolved tokens and `2` deduplicated repeats `R129 же -> ж`, `R330 хоч`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **47 / 500** | Distinct sampled entries with ≥1 defect (`15` overlap two categories) |
| **Sample defect rate** | **9.40%** (`9.4%`) | 95% Wilson CI: **[7.14%, 12.28%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **21 / 500** (`4.20%`) | 12 Cyrillic character-name hijacks, 8 proper-noun/suffix/rare-homograph hijacks (incl. missing `тис` = "thousand"), 1 factual mood error (`говорить`) |
| 2. `wrong_pos` | **14 / 500** (`2.80%`) | Non-lexical `character` (`12`), `name` (`#027 по`), and `suffix` (`#424 но`) at `S0` on top-500 common words |
| 3. `broken_lemma_or_inflection_link` | **26 / 500** (`5.20%`) | `{{uk-personal pronouns}}` cross-table capture onto `я` (`19`), `6` unranked `rowid` homograph tie-break losses, plus `#367 росія -> ₚосія` |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, boilerplate-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **1 / 500** (`0.20%`) | `#367 росія` outgoing `inflections.lemma` `ₚосія` starts with Latin subscript `U+209A` (`ₚ`) |
| **Top-500 raw coverage** | **99.4%** (`497 / 500`) | `492` exact hits + `5` inflection hits (`R129 же`, `R250 хоча`, `R302 чином`, `R458 сайті`, `R488 випадку`), `3` unresolved (`ст`, `что`, `го`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `в` at `R1` through `#500` `виконання` at `R505`) in `/tmp/lector-dict-audit/bundles/uk-top500.txt`, drawn from `scripts/coverage-corpus-uk.txt` (`4,886` Ukrainian-alphabet tokens from `wordfreq-uk`). Skipping the `3` unresolved raw tokens (`R252 ст`, `R272 что`, `R287 го`) and `2` duplicate lemma resolutions (`R129 INFL(же) -> ж`, `R330 EXACT хоч` already resolved via `R250 INFL(хоча) -> хоч`) yields `500` distinct dictionary entries (`496` `EXACT`, `4` `INFL`).
- **Direct SQLite & runtime verification:** Every sampled entry `#001`–`#500` was inspected line-by-line, and all multi-POS entries, `form-of` targets, outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid`, `etymology`, `ipa`, and `related_forms` were verified read-only against `/tmp/lector-dict-audit/dbs/dictionary-uk.db` (plus cross-checked against `ReaderApp/api/src/lib/lookup/entry.ts`).
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`79` flagged):** Every one of the `79` flagged entries (`#031 які`, `#037 року`, `#071 всі`, `#075 того`, `#077 цього`, etc.) is a valid multi-row Wiktionary `"inflection of <lemma>:"` header followed immediately by `S1+` grammatical tags under the same POS, with existing target lemmas (`0` colon defects; note `#429 вулиці` carries a minor `singular` vs `plural` typo on sub-sense `S2` while `S0` and `S1` are accurate).
  - **`FORM_OF_MISSING_TARGET` (`8` flagged):** Seven entries (`#153 знаю`, `#378 подобається`, `#407 відбувається`, `#410 знає`, `#411 зробив`, `#478 стали`, `#490 народився`) contain aspect markers `impf` / `pf` inside the Wiktionary gloss (`"... of зна́ти impf (znáty)"`) that `parseFormOfGloss` leaves on `targetClean` (`знати impf`); all `7` underlying lemmas (`знати`, `подобатися`, `відбуватися`, `зробити`, `стати`, `народитися`) exist in `entries` with full senses and win in `inflections`, so `ReaderApp` resolves all `7` via its `inflections` fallback. The 8th entry (`#481 ато`) is a multi-word acronym expansion (`адміністрати́вно-територіа́льна одини́ця`) carrying an inline English gloss (`“administrative division”`), alongside `S1`/`S2` (`Anti-Terrorist Operation`). None of the `8` is a broken link.
  - **Pure-letter corpus artifacts (`10` `LETTER_OR_CHAR_S0` entries excluded):** Single-letter entries `#052 с`, `#103 и`, `#107 р`, `#119 м`, `#219 п`, `#313 х`, `#346 т`, `#408 г`, `#465 е`, and `#468 н` represent `wordfreq` dot/hyphen splits from Ukrainian abbreviations (`с.` = *село/сторінка*, `р.` = *рік*, `м.` = *місто/метр*, `п.` = *пункт*, `т.` = *тощо/тонна*, `г.` = *година/грам*, `н.е.` = *нашої ери*), Roman numerals (`х`), or Russian-text leaks (`и`, `с`). In `dictionary-uk.db` these `10` keys have only `[character]` senses, all `10` alphabetical ordinals (`22nd`, `11th`, `21st`, `17th`, `20th`, `26th`, `23rd`, `4th`, `7th`, `18th`) are accurate, and they are **not** penalized—unlike the `12` single-letter entries that ARE real words with lexical senses buried behind `[character]` (`в`, `і`, `у`, `з`, `а`, `я`, `є`, `й`, `ж`, `б`, `о`, `к`).
  - **Genuine proper nouns, valid variants & living-homograph polysemy:** All `19` true top-500 proper names (`україни`, `україні`, `сша`, `україна`, `росії`, `порошенко`, `київ`, `україну`, `києві`, `рф`, `єс`, `олександр`, `києва`, `володимир`, `криму`, `росія`, `сбу`, `європи`, `польщі`), valid variant/form-of pointers whose target lemma exists (`#040 із -> з`, `#089 зі -> з`, `#319 землі -> земля` where `земля` has `S0:[name] Earth` before `S1:[noun] earth`), and common everyday dual-POS homographs where `S0` is a standard living modern word (`#145 ніж` `[noun] knife` before `[conj] than`, `#286 мати` `[noun] mother` before `[verb] to have`, `#385 часом` `time` instr. before `sometimes`, `#419 типу` `type` gen. before `kind of`, `#085 більше` / `#310 раніше` / `#448 менше` comparative `adj` before `adv`, `#397 діти` `children` before `put`, `#201 поки`, `#481 ато`, `#064 хто` `[conj] who` before `[pron] who`) were **not** counted as defects and are noted for future sense ranking. (Also note `#016 для` has a stray sense-number artifact `for (2)` while still giving the right core gloss `"for"`.)

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 21 / 500)

Zero entries in the sample (or DB) have `0` senses or empty glosses, and all `79` colon-header inflection entries expand cleanly at `S1+`. However, **21 entries** fail at `sort_order = 0` due to `sensesRanked = false` preserving Wiktionary alphabetical POS/etymology ordering—led by `12` Cyrillic `[character]` letter definitions hijacking core words, `8` proper-noun/suffix/rare-homograph hijacks (including missing abbreviation sense `"thousand"` on `#325 тис`), and `1` factual mood error (`#464 говорить`):

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `в` | `[character] The third letter of the Ukrainian alphabet, called ве (ve)...` | `[prep] in, at / in, into, to` (`S1–S2`) |
| `#004` | 4 | `і` | `[character] The twelfth letter of the Ukrainian alphabet, called і (i)...` | `[conj] and, also, even` (`S1`) |
| `#005` | 5 | `у` | `[character] The twenty-fourth letter of the Ukrainian alphabet, called у (u)...` | `[prep] in, at / in, into, to` (`S1–S3`) |
| `#006` | 6 | `з` | `[character] The tenth letter of the Ukrainian alphabet, called зе (ze)...` | `[prep] from, of, with` (`S1–S4`) |
| `#012` | 12 | `а` | `[character] The first letter of the Ukrainian alphabet, called а (a)...` | `[conj] and, and yet, but` (`S1`) |
| `#013` | 13 | `я` | `[character] The twenty-sixth letter of the Ukrainian alphabet, called я (ja)...` (wrong ordinal vs `S1` 33rd) | `[pron] I (first-person singular subject pronoun)` (`S2`) |
| `#025` | 25 | `є` | `[character] The eighth letter of the Ukrainian alphabet, called є (je)...` | `[verb] present indicative of бу́ти (búty): am, is, are` (`S1`) |
| `#027` | 27 | `по` | `[name] Po (a river in Italy)` (`S1` Petro Poroshenko) | `[prep] along, by, on, after, each` (`S2–S28`) |
| `#029` | 29 | `й` | `[character] The fourteenth letter of the Ukrainian alphabet, called йот (jot)...` | `[conj] and` (`S1`) |
| `#044` | 44 | `ж` | `[character] The ninth letter of the Ukrainian alphabet, called же (že)...` | `[particle] emphatic topic particle ('really, after all')` (`S1`) |
| `#068` | 68 | `б` | `[character] The second letter of the Ukrainian alphabet, called бе (be)...` | `[particle] alternative form of би (by)` (`'would'`, `S1`) |
| `#084` | 84 | `треба` | `[noun] rite, ceremony (religious)` | `[adj] used to express necessity: (one) must, (one) has to` (`S1`) |
| `#105` | 105 | `о` | `[character] The nineteenth letter of the Ukrainian alphabet, called о (o)...` (`S1` letter name) | `[prep] at (time in hours) / against` (`S2–S3`) |
| `#188` | 189 | `к` | `[character] The fifteenth letter of the Ukrainian alphabet, called ка (ka)...` | `[prep] to, toward; by, for; against` (`S1–S3`) |
| `#267` | 269 | `протягом` | `[noun] instrumental singular of про́тяг (prótjah)` (`'draught/draft'`) | `[prep] during, over the course of; for` (`S1–S2`) |
| `#283` | 286 | `став` | `[noun] pond` (`S1` impv. of `ста́вити`; `S2` past of `ста́ти impf` [wrong aspect]) | `[verb] masculine singular past indicative of ста́ти pf` (`'became'`) |
| `#325` | 329 | `тис` | `[noun] yew (tree or shrub)` (`S1` yew wood; `S2` impv. of `ти́снути`) | `[noun] abbreviation of ти́сяча (týsjača)` (`'thousand'`, stranded on `тис.`) |
| `#424` | 429 | `но` | `[suffix] used to soften a command and/or to indicate a recommendation` | `[conj]`/`[particle]` `but, yet; come on!` (`S1`) |
| `#426` | 431 | `стала` | `[adj] feminine nominative/vocative singular of ста́лий (stályj)` (`S1 [noun] constant`) | `[verb] feminine singular past indicative of ста́ти pf` (`'became'`, `S2`) |
| `#446` | 451 | `ласка` | `[noun] weasel (mammal, Mustela nivalis)` (`S3` dangling `in expressions`) | `[noun] kindness, grace, favor; caress` (`'please'` in `будь ласка`) |
| `#464` | 469 | `говорить` | `[verb] third-person singular present imperative of говори́ти (hovorýty)` | `[verb] third-person singular present indicative of говори́ти` |

*(Downstream impact: Upstream `S0` hijacks also degrade lemma previews in `uk-top500.txt` for `#040 із -> з [character]`, `#089 зі -> з [character]`, `#041 мене -> я [character]`, `#043 мені -> я [character]`, `R129 же -> ж [character]`, `#319 землі -> земля [name:Earth]`, and `#082 має` / `#159 мають` / `#330 мав` / `#352 маю` -> `мати [noun:mother]`. On `#267 протягом`, `S2` also leaks raw colon syntax `for (:period of time)`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 14 / 500)

Fourteen top-500 words carry a non-lexical `S0.pos` (`character`, `name`, or `suffix`) due to homograph hijack at `sort_order = 0`. Zero entries in the sample (or full DB) have `NULL`, empty, or invalid POS tags, and the remaining `7` Category 1 entries carry valid lexical POS tags matching their hijacking `S0` glosses (`noun`, `adj`, `verb`) and are counted under Category 1 only per the POS rubric.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `в` | `character` (`The third letter of the Ukrainian alphabet...`) | `prep` |
| `#004` | 4 | `і` | `character` (`The twelfth letter of the Ukrainian alphabet...`) | `conj` |
| `#005` | 5 | `у` | `character` (`The twenty-fourth letter of the Ukrainian alphabet...`) | `prep` |
| `#006` | 6 | `з` | `character` (`The tenth letter of the Ukrainian alphabet...`) | `prep` |
| `#012` | 12 | `а` | `character` (`The first letter of the Ukrainian alphabet...`) | `conj` |
| `#013` | 13 | `я` | `character` (`The twenty-sixth letter of the Ukrainian alphabet...`) | `pron` |
| `#025` | 25 | `є` | `character` (`The eighth letter of the Ukrainian alphabet...`) | `verb` |
| `#027` | 27 | `по` | `name` (`Po (a river in Italy)`) | `prep` |
| `#029` | 29 | `й` | `character` (`The fourteenth letter of the Ukrainian alphabet...`) | `conj` |
| `#044` | 44 | `ж` | `character` (`The ninth letter of the Ukrainian alphabet...`) | `particle` |
| `#068` | 68 | `б` | `character` (`The second letter of the Ukrainian alphabet...`) | `particle` |
| `#105` | 105 | `о` | `character` (`The nineteenth letter of the Ukrainian alphabet...`) | `prep` |
| `#188` | 189 | `к` | `character` (`The fifteenth letter of the Ukrainian alphabet...`) | `prep` |
| `#424` | 429 | `но` | `suffix` (`used to soften a command and/or to indicate a recommendation`) | `conj` / `particle` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 26 / 500)

Zero `inflections` rows are orphaned, zero point to zero-sense entries, zero self-loop, and all `8` `FORM_OF_MISSING_TARGET` hits resolve cleanly in the DB. However, **26 entries** exhibit broken or hijacked `inflections` links (plus `1` corrupted mixed-script incoming link on `#367 росія`):

- **19 oblique/inflected personal & reflexive pronouns hijacked by Wiktionary's `{{uk-personal pronouns}}` navbox:** Because `wiktextract` expands Ukrainian Wiktionary's 12-lemma personal-pronoun paradigm table onto every pronoun form starting with **`я` (`rowid` first)**, all `19` non-`я` inflected pronoun forms below link first to `я` (`[character]`) ahead of their true pronoun lemmas (`він`/`воно`, `ми`, `вона`, `вони`, `ви`, `ти`, `себе`):
  - `#022` `R22` `його` → `я` (`rowid=243`) ahead of `він` (`rowid=247`) / `воно` (`rowid=249`)
  - `#054` `R54` `нас` → `я` (`rowid=412`) ahead of `ми` (`rowid=413`)
  - `#057` `R57` `її` → `я` (`rowid=340`) ahead of `вона` (`rowid=343`)
  - `#063` `R63` `їх` → `я` (`rowid=459`) ahead of `вони` (`rowid=468`)
  - `#091` `R91` `вас` → `я` (`rowid=195`) ahead of `ви` (`rowid=202`)
  - `#093` `R93` `вам` → `я` (`rowid=207`) ahead of `ви` (`rowid=214`)
  - `#106` `R106` `них` → `я` (`rowid=471`) ahead of `вони` (`rowid=479`)
  - `#120` `R120` `нам` → `я` (`rowid=424`) ahead of `ми` (`rowid=425`)
  - `#125` `R125` `тебе` → `я` (`rowid=148`) ahead of `ти` (`rowid=153`)
  - `#135` `R136` `нього` → `я` (`rowid=256`) ahead of `він` (`rowid=260`) / `воно` (`rowid=262`)
  - `#140` `R141` `йому` → `я` (`rowid=268`) ahead of `він` (`rowid=272`) / `воно` (`rowid=274`)
  - `#155` `R156` `собі` → `я` (`rowid=519`) ahead of `себе` (`rowid=521`)
  - `#172` `R173` `тобі` → `я` (`rowid=160`) ahead of `ти` (`rowid=165`)
  - `#194` `R195` `їм` → `я` (`rowid=483`) ahead of `вони` (`rowid=491`)
  - `#228` `R229` `неї` → `я` (`rowid=352`) ahead of `вона` (`rowid=355`)
  - `#272` `R275` `ним` → `я` (`rowid=280`) ahead of `він` (`rowid=284`) / `воно` (`rowid=286`)
  - `#374` `R379` `ними` → `я` (`rowid=496`) ahead of `вони` (`rowid=504`)
  - `#383` `R388` `собою` → `я` (`rowid=531`) ahead of `себе` (`rowid=533`)
  - `#405` `R410` `їй` → `я` (`rowid=364`) ahead of `вона` (`rowid=367`)
- **6 non-pronoun inflected forms losing unranked `rowid` tie-breaks to wrong homographs + 1 corrupted mixed-script lemma link (`#367 росія`):**

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma (`rowid 2`) |
| --- | ---: | --- | --- | --- |
| `#037` | 37 | `року` | `rowid=19242 -> рок (genitive)` (`[noun] rock music`) | `рік` (`rowid=19243`, `[noun] year`) |
| `#081` | 81 | `яка` | `rowid=7828 -> як (genitive)` (`[adv] how` / `[noun] yak`) | `який` (`rowid=7829`, `[pron] what, which`) |
| `#202` | 203 | `роботи` | `rowid=17167 -> робот (nominative,plural)` (`[noun] robot`) | `робота` (`rowid=17168`, `[noun] work`) |
| `#216` | 217 | `яку` | `rowid=7834 -> як (dative,singular)` (`[adv] how` / `[noun] yak`) | `який` (`rowid=7835`, `[pron] what, which`) |
| `#257` | 259 | `роботу` | `rowid=17171 -> робот (dative,singular)` (`[noun] robot`) | `робота` (`rowid=17172`, `[noun] work`) |
| `#352` | 357 | `маю` | `rowid=1037 -> май (dative,singular)` (`[noun] May`) | `мати` (`rowid=1038`, `[verb] to have`) |
| `#367` | 372 | `росія` | `росія -> ₚосія (alternative)` (`lemma` starts with Latin subscript `U+209A` `ₚ`) | Clean Cyrillic lemma / remove corrupted `ₚосія` |

*(Note: The `8` base nominative/reflexive pronoun lemmas `#021 він`, `#026 ви`, `#028 ми`, `#039 вони`, `#050 ти`, `#070 вона`, `#102 себе`, and `#244 воно` also carry the 12-lemma `personal,pronoun` navbox rows with `я` first, while `#041 мене` and `#043 мені` link to their true lemma `я` [whose `S0` is `[character]`]. Additionally, non-inflected base headwords carry noisy incoming `inflections` rows masked by `EXACT` lookup—including `#027 по -> порошенко`, `#034 коли -> кола`, `#036 або -> аба`, `#079 при -> перти`, `#092 зараз -> зараза`, `#116 рік -> ріка`, `#162 серед -> середа`, `#181 три -> терти`, `#195 гроші -> грош`, `#245 президент -> президентка`, `#249 хоч -> хотіти`, `#254 київ -> кий`, `#334 олександр -> олександра`, `#359 володимир -> володимира`, `#406 влада -> владислава`, `#422 мало -> мати`, `#433 знати -> зазнати`, `#441 аби -> аба`, `#485 досі -> доха`, `#486 жаль -> жалити`, and `#496 стати -> ставати`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token corresponds to a real Ukrainian headword, inflection, proper name, initialism, or corpus-split Cyrillic letter with substantive or valid character definitions, and `497 / 500` (`99.4%`) carry clean IPA transcriptions (`3` lack IPA: `#264 млн`, `#327 єс`, `#424 но`).

---

### 5. Encoding Problems (`encoding_problem`: 1 / 500)

One sampled entry (`#367 росія`) carries a mixed-script `inflections.lemma` key (`ₚосія`, UTF-8 `E2 82 9A D0 BE D1 81 D1 96 D1 8F`) starting with **Latin Subscript Small Letter P (`U+209A`, `ₚ`)** instead of Cyrillic `п`/`р`. All `500` sampled `entries.word` keys are NFC UTF-8, and zero sampled rows in `entries`, `senses`, or `related_forms` contain `U+FFFD`, mojibake, raw wiki markup, HTML entities/tags, or stray invisible control characters.

| #Index | Corpus Rank | Word | Field | Defect Detail |
| --- | ---: | --- | --- | --- |
| `#367` | 372 | `росія` | `inflections.lemma` | `ₚосія` (`alternative`) begins with Latin subscript `U+209A` (`ₚ`) mixed with Cyrillic |

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-uk.txt` (`4,886` lowercase `[а-щьюяґєіїʼ'-]+` tokens from `wordfreq-uk`).
- **Raw top-500 coverage:** **99.4%** (`497 / 500` resolved: `492` `EXACT` hits + `5` `INFL` hits: `R129 же -> ж`, `R250 хоча -> хоч`, `R302 чином -> чин`, `R458 сайті -> сайт`, `R488 випадку -> випадок`).
- **Unresolved tokens (`3`):**
  1. `R252 ст` — Genuine dotless Ukrainian abbreviation (*стаття* / *сторінка* / *століття*), unresolved only because `entries` stores punctuated `ст.`.
  2. `R272 что` — Russian conjunction/pronoun leak in `wordfreq-uk` mixed web/subtitle text (kept by `gen-coverage-corpus-uk.py` because all three characters belong to the Ukrainian Cyrillic range).
  3. `R287 го` — Hyphen-split Ukrainian ordinal genitive ending (`1-го`, `20-го`, `-го`) stripped by `wordfreq` tokenization (`-го` is not stored in `entries` or `inflections`).
- **Estimates:** `raw_unresolved = 3`, `genuine_missing_estimate = 1` (`ст`), `agglutinative_or_clitic_estimate = 0`.
- **Sample IPA coverage:** `497 / 500` (`99.4%`) carry IPA; only `3` lack IPA (`#264 млн`, `#327 єс`, `#424 но`). Note `#481 ато` carries adverb stress IPA `[ɐˈtɔ]` (`ато́`) rather than acronym `[a tɛ ˈo]` (`АТО`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `55,652` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` inflections pointing to zero-sense entries, `0` self-loop `inflections`, and `0` `table-tags`/`inflection-template` rows.
- **Inflection tag health (`355,623` rows):**
  - `328` `personal,pronoun` cross-linked rows emitted across `12` pronoun lemmas (`я`, `ми`, `себе`, `вона`, `він`, `ти`, `воно`, `ви`, `вони`, `їх`, `її`, `його`).
  - `9` bare `form` rows (reported as `error_unrecognized_form_inflections = 9` in stats, e.g., `mʺjazovyj -> м'язовий`, `pʺjasty -> п'ясти`, and censored terms `x*j -> х*й`), `7` `error-unknown-tag` rows (`раза -> раз`, `імени -> ім'я`, `добріший -> добрий`), `105` `canonical` rows (`головою -> голові`, `упасти -> упав`, `бізнес -> бизнес`), and `2,913` `alternative` rows.
- **IPA & etymology coverage DB-wide:** `54,935 / 55,652` (`98.71%`) entries have IPA (`717` missing); `29,859 / 55,652` (`53.65%`) entries have non-empty etymology (`25,793` NULL/empty).
- **Full-DB encoding scan (`0` in top-500 entries, `0` `U+FFFD`, `0` non-NFC `entries.word`, `0` HTML/wiki markup):**
  - `entries.etymology:control_or_invisible` (`145` entries): `143` contain `U+2060` (WORD JOINER) in `{{etymon}}` trees (`азербайджан`, `собачий`, `шах`, `ксеркс`), `1` contains `U+00AD` (SOFT HYPHEN, `конспект`), and `1` contains `U+202C` (POP DIRECTIONAL FORMATTING, `мю`).
  - `mixed_script` entries & inflections: `5` `entries.word` (`ₚосія` with Latin subscript `U+209A`, `qr-код`, `роzzія`, `ip-адреса`, `n-гранник`), `73` `inflections.form` (`cальвадорcький -> сальвадор`, `богдaн -> богдан`, `шумнo -> шумно`, `рашиzм -> рашизм`), and `43` `inflections.lemma` (including `росія -> ₚосія`).
- **Full-DB junk scan (`0` in top-500 sample):**
  - `entries.punct_or_digit_only` (`4` rows: `№`, `'`, `-∅`, `)))`), `entries.non_target_script` (`99` rows, mostly valid abbreviations with periods like `напр.`, `г.`, `р.`, `с.`, `ст.`, `обл.`, multi-word proverbs, and `z`), `senses.stub_lt2` (`1` row: `зілля` `S1` `"."`), `1` `related_forms` digit artifact (`країна -> країна 404`), and `0` placeholder `See ...` stubs (all `3` `senses.boilerplate` hits—`бувай`, `бувайте`, `наразі`—are valid English `"see you..."` farewell glosses).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-uk.txt` and rank `senses` (`sensesRanked`):**
   - Rank `[character]` letter entries (`в`, `і`, `у`, `з`, `а`, `я`, `є`, `й`, `ж`, `б`, `о`, `к`), proper nouns (`по`, `земля`), suffix `-но` (`но`), and rare/literary homographs (`треба`, `протягом`, `став`, `стала`, `ласка`, `мати`, `ніж`) below their high-frequency lexical/grammatical meanings.
   - Populating `entries.rank` simultaneously resolves all `6` non-pronoun `rowid` inflection tie-breaks (`року -> рік` over `рок`, `яка`/`яку -> який` over `як`, `роботи`/`роботу -> робота` over `робот`, `маю -> мати` over `май`) as well as incoming base-lemma noise (`рік -> ріка`, `три -> терти`, `київ -> кий`, `аби -> аба`, `досі -> доха`).
2. **Exclude `{{uk-personal pronouns}}` cross-paradigm rows during `uk` build:**
   - Stop emitting cross-lemma `personal,pronoun` `inflections` rows across distinct pronouns (so `його`/`нього`/`йому`/`ним` map only to `він`/`воно`, `нас`/`нам` to `ми`, `її`/`неї`/`їй` to `вона`, `їх`/`них`/`їм`/`ними` to `вони`, `вас`/`вам` to `ви`, `тебе`/`тобі` to `ти`, `собі`/`собою` to `себе`, and `мене`/`мені` to `я`), eliminating `19` of `26` Category 3 defects.
3. **Strip `impf`/`pf` aspect tags in `ReaderApp` `parseFormOfGloss` and fix Wiktionary extraction bugs:**
   - In `ReaderApp/api/src/lib/lookup/entry.ts`, strip trailing `\s+(?:impf|pf)\b` from `targetClean` so `зна́ти impf`, `подо́батися impf`, `відбува́тися impf`, `зроби́ти pf`, `ста́ти pf`, and `народи́тися pf` match their lemmas directly without relying on `inflections` fallback.
   - Add dotless abbreviation entries/aliases for `ст` (`ст.`) and `тис` (`тис.` = `"thousand"`), fix the factual mood error on `#464 говорить` (`present imperative` → `present indicative`) and sub-sense `singular` → `plural` typo on `#429 вулиці`, and clean minor extraction artifacts (`for (2)` on `для`, `(:period of time)` on `протягом`, `зілля` `S1` `"."`, `U+2060`/`U+00AD`/`U+202C` in `etymology`, and mixed-script Latin lookalike `inflections`).
