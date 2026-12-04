# Bengali (`bn`) Dictionary Quality Audit

- **Language:** Bengali (`bn`)
- **Release tag:** `dict-bn-2026-11-13`
- **SHA-256:** `ba097559ee1f6782f20dc07dfc26c6a9235f4377ea45f84f6a2bf06fc0c40427`
- **File size:** `9.27 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Bengali.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `10,099` entries · `16,059` senses · `40,039` inflections · `5,911` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-bn.txt` (`454` `EXACT` + `46` `INFL`; cutoff rank `R656`, skipping `46` unresolved raw tokens and `110` deduplicated repeats)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **34 / 500** | Distinct sampled entries with >=1 defect (`#004`, `#017`, `#188`, `#253`, `#347`, `#408` span `2` categories; `#359` spans `3`) |
| **Sample defect rate** | **6.80%** (`6.8%`) | 95% Wilson CI: **[4.91%, 9.35%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **29 / 500** (`5.80%`) | Letter-name hijacks (`3`), archaic/Sanskritic/dialectal hijacks (`11`), bare morphological/regional pointers (`4`), missing primary senses/inflections (`9`), factual gloss errors (`2`) |
| 2. `wrong_pos` | **7 / 500** (`1.40%`) | `character` on core pronouns/conjunction (`#004 ও`, `#017 এ`, `#347 ঐ`), `name` on verb/noun (`#253 পারি`, `#359 ভোট`), `noun` contradicting verb/adj (`#188 দেয়া`, `#256 সরকারি`) |
| 3. `broken_lemma_or_inflection_link` | **5 / 500** (`1.00%`) | `4` wrong winning `INFL` lemmas (`হলো->ইচ্ছা হওয়া`, `ফলে->ফলা`, `সহ->সহা`, `গড়ে->গড়`) + `1` dangling clipping target (`#499 আওয়ামী -> বাংলাদেশ আওয়ামী লীগ`) |
| 4. `junk_entry` | **1 / 500** (`0.20%`) | `#359 ভোট` (sole sense is archaic exonym `Bhutan`, completely lacking the common word `"vote"`) |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | `0` real corruptions (`4` `entries.etymology` `U+2060` hits on `#051 নয়`, `#082 দেখা`, `#087 বেশী`, `#487 তুই` are benign paired `/⁠...⁠/` Lua slash wrappers; `0` `U+202C`/`U+FFFD`/mojibake/markup in top 500) |
| **Top-500 raw token coverage** | **90.8%** (`454 / 500`) | `380` exact + `74` via `inflections` (`46` unresolved: `27` agglutinative/clitic forms [`25` recovered by `bn.morphology.clitics` + `2` detached `-টি`/`-তে`] + `19` missing DB entries/inflections/variants) |

---

## Methodology & Sampling Notes

- **Sampling:** Inspected all `500` lines (`#001` `না` at `R1` through `#500` `করেছিলেন` at `R656`) of `/tmp/lector-dict-audit/bundles/bn-top500.txt`, built from `ReaderApp/scripts/coverage-corpus-bn.txt` (`4,915` Bengali-script tokens from `wordfreq-bn`; `foldWord` is pure NFC because Bengali has no letter case).
- **Direct SQLite verification:** Inspected every entry `#001`–`#500` in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-bn.db` (`entries`, `senses`, `inflections`, `related_forms`, `meta`), examining all `senses` (`sort_order`), all outgoing `inflections` rows (`rowid`, `lemma`, `type`), `form-of` target resolution, IPA, and `etymology` codepoints.
- **Automated flag & calibration decisions (`FLAGS` treated as hints only):**
  - **`AFFIX_LEMMA_INFL` (`6` flagged, `0` defects):** All `6` (`#006 থেকে`, `#029 ছিল`, `#045 আছে`, `#145 ছিলেন`, `#215 থাকা`, `#321 আছেন`) link to **`আছ-`**, which is a legitimate Bengali verbal root entry in Wiktionary (`S0:[verb] to have; to possess`, `S1:[verb] there be; to exist`, `S2:[verb] to be (somewhere)`, `S3:[verb] to be (in a state)`), not an affix stub.
  - **`DANGLING_COLON` (`2` flagged, `0` defects):** `#016 হবে` (`inflection of হওয়া (hoōẇa):`) and `#104 করবে` (`inflection of করা (kora):`) are valid multi-row Wiktionary headers immediately expanded by grammatical sub-definitions at `S1–S2` with existing targets (`হওয়া`, `করা`).
  - **`LETTER_OR_CHAR_S0` (`5` flagged, `3` flagged as defects):** `#004 ও` (`R4`), `#017 এ` (`R18`), and `#347 ঐ` (`R410`) are living standalone Bengali pronouns/conjunctions/demonstratives hijacked at `S0` by `[character]` letter names. By contrast, `#171 র` (`R190`) and `#257 ই` (`R297`) are not standalone words in Bengali (reflecting `wordfreq-bn` splits of genitive `-র` and hyphenated `ই-মেইল` / emphatic `-ই`); their `[character]` glosses are accurate and do not suppress a standalone Bengali word (`0` defects).
  - **`PROPER_NOUN_S0` (`5` flagged, `1` flagged as defect):** Country and language names (`#083 বাংলাদেশ`, `#135 বাংলাদেশের`, `#189 বাংলা`, `#198 ভারত`) plus city/brand/surname entries (`#271 খান`, `#331 বাংলাদেশে`, `#364 পাকিস্তান`, `#426 পাকিস্তানের`, `#475 চট্টগ্রাম`, `#478 ফেসবুক`, `#491 ভারতে`) are legitimate top-500 proper names (`0` defects). Only `#253 পারি` (`Paris` ahead of modal verb `"I can"`), plus unflagged `#359 ভোট` (`Bhutan` ahead of missing `"vote"`), are flagged.
  - **`FORM_OF_MISSING_TARGET` (`1` flagged, `1` defect):** `#499 আওয়ামী` (`clipping of বাংলাদেশ আওয়ামী লীগ`) genuinely fails target lookup because `বাংলাদেশ আওয়ামী লীগ` is absent from `entries` (while `আওয়ামী লীগ` exists).
  - **Valid `form-of` variants, corpus hyphen-splits, & close polysemy excluded:** Standard variant/form-of entries whose targets resolve cleanly (`#053 নেই -> নাই`, `#106 মতো -> মত`, `#219 কিভাবে -> কীভাবে`, `#254 বের -> বাহির`, `#276 কখনো -> কখনও`, `#325 এগোনো -> এগোনো/আগানো`, `#400 জন্যে -> জন্য`) and valid polysemous/homographic words (`#021 কি`, `#046 পর`, `#114 মত`, `#122 প্রায়`, `#159 ঢাকা` [`to cover` before `Dhaka`], `#169 ভাল`, `#178 আল` [corpus-split Arabic `আল-` / dialectal `আলো`], `#194 উত্তর`, `#230 ভাবে`, `#240 প্রয়োজন`, `#247 মানে`, `#268 অর্থ`, `#286 আসলে`, `#305 কর`, `#315 বাস`, `#369 গুলি`, `#377 স্ত্রী`, `#395 রহমান`, `#441 আহমদ`, `#447 বিচার`, `#492 যুক্তরাষ্ট্র`) are **not** counted as defects.
  - **Strict `wrong_pos` rule:** Only non-lexical/proper-name POS tags (`character`, `name`) on top-500 common words or direct `S0.pos` vs meaning contradictions (`#188 দেয়া`, `#256 সরকারি`) are counted in Category 2 (`7` entries). Valid lexical homographs (`noun`/`adj`/`conj`/`num`/`adv`) are not double-counted.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 29 / 500)

Zero entries have missing senses or empty glosses, and both colon headers (`#016`, `#104`) expand cleanly at `S1+`. However, **29 sampled entries** fail at `sort_order = 0` across five recurring patterns:

#### A. Letter-name & archaic proper-noun hijacks (`5`)

| #Index | Rank | Word | Actual `S0` | Expected `S0` |
| --- | ---: | --- | --- | --- |
| `#004` | R4 | `ও` | `[character]` `The tenth character in the Bengali abugida` (`S1–S4` `he/she/it`, `that`, `also`, `and`) | `[conj]`/`[pron]` `and; also; he, she, it; that` |
| `#017` | R18 | `এ` | `[character]` `The eighth character in the Bengali abugida.` (`S1–S2` `he/she/it`, `this`) | `[pron]` `this (near demonstrative); he, she, it` |
| `#253` | R292 | `পারি` | `[name]` `Paris (the capital and largest city of France)` (`S1` 1sg present of `পারা`) | `[verb]` `first-person simple present of পারা` (`"I/we can"`) |
| `#347` | R410 | `ঐ` | `[character]` `The ninth character in the Bengali abugida` (`S1` variant of `ওই`) | `[pron]`/`[adj]` `that (alternative spelling of ওই)` |
| `#359` | R426 | `ভোট` | `[name]` `Bhutan (a country in South Asia, in the Himalayas)` (sole sense) | `[noun]` `vote, ballot, election poll` |

#### B. Archaic, Sanskritic etymological, or dialectal homographs ahead of modern core senses (`11`)

- **`#010` `হয়` (`R10`):** `S0:[conj] either` (`S1:[noun] horse`) ahead of `S2:[verb] third-person familiar present indicative of হওয়া` (`"is, becomes, happens"`).
- **`#051` `নয়` (`R54`):** `S0:[num] nine` and `S1–S3` rare Sanskritic nouns (`moral principle`, `politics, sociology`, `theology, ethics`) ahead of `S4:[verb] alternative form of নহে (nohe), familiar third-person present of নহা` (`"is not, not"` — dominant at `R54` right next to `R53 এখন` and `R55 পারে`; note `নহে` is absent from `entries`).
- **`#091` `শেষ` (`R96`):** `S0:[noun] remainder, balance` (Sanskrit etymological *śeṣa*) ahead of `S1:[noun] conclusion, finish, end`, `S6:[adj] done, completed, finished`, and `S8:[adj] last, final`.
- **`#272` `পরিবর্তন` (`R317`):** `S0:[noun] exchange, barter` (rare Sanskritic etymology) ahead of `S1:[noun] change, transformation` and `S2:[noun] alteration, modification`.
- **`#284` `অনুযায়ী` (`R330`):** `S0:[adj] going after, following` (literal Sanskrit *anuyāyin* gloss) ahead of `S1:[adj] consequent upon, depending on, according to` and `S3:[adv] according to`.
- **`#301` `সম্ভব` (`R355`):** `S0:[noun] birth, origin` (`S1` `probability`, `S2` `born, originated`) ahead of `S3:[adj] likely, probable` and `S4:[adj] possible`.
- **`#313` `চান` (`R369`):** `S0:[noun] bath, shower` and `S1:[noun] moon` (dialectal spellings of `স্নান`/`চাঁদ`) ahead of `S2:[verb] second-person/third-person polite present simple of চাওয়া` (`"you/he/she wants"`).
- **`#358` `বার` (`R425`):** `S0:[noun] gate` and `S1:[noun] court` (archaic Sanskritic *vāra*) ahead of `S2:[noun] time; day` and `S3:[classifier] A measure word for occurrences`.
- **`#405` `আলী` (`R507`):** `S0:[adj] noble, great, generous` (Arabic etymological gloss of *ʿalī*, unused as a Bengali adjective) ahead of `S1–S3:[name] Ali (fourth Caliph / male given name / surname)`.
- **`#432` `খুন` (`R548`):** `S0:[adj] worried, troubled (to death)` (rare idiomatic adjective) ahead of `S1:[noun] murder, bloodshed` and `S2:[noun] blood`.
- **`#436` `রায়` (`R556`):** `S0:[noun] a title used by Hindu kings and zamindars` (`S1:[name] Ray/Roy`) ahead of `S2:[noun] opinion, belief` (and missing court `"verdict, ruling"`, adjacent to `R555 মামলা` `"lawsuit"`).

#### C. Bare morphological-stem or regional-dialect pointers (`4`)

- **`#060` `তা` (`R63`):** `S0:[pron] oblique base of সে (śe)` (bound morphological stem label) ahead of standalone `S1:[pron] it` and `S2:[pron] that`.
- **`#068` `হিসেব` (`R71`, `INFL(হিসেবে)`):** Sole sense `S0:[noun] Rarh form of হিসাব (hiśab)` lacks any English gloss and returns `null` from `ReaderApp`'s `parseFormOfGloss` because `'Rarh'` is not in `GRAMMATICAL_TAG_WORDS`.
- **`#080` `তো` (`R84`):** `S0:[pron] oblique base of তুই (tui)` (bound stem only seen in `তোর`/`তোকে`) hijacks `S0` ahead of `S1–S5:[particle]` (`"then, indeed, so"`).
- **`#188` `দেয়া` (`R212`):** Sole sense `S0:[noun] Varendra form of দেওয়া (deōẇa)` carries `noun` POS from obsolete `দেবতা` (`"cloud"`), lacks any English gloss, and returns `null` from `parseFormOfGloss`.

#### D. Missing primary lexical senses or dominant inflection meanings (`7`)

- **`#043` `করার` (`R46`):** Sole sense `S0:[noun] agreement, condition, promise, stipulation` (rare Arabic *qarār* borrowing) completely omits the Rank-46 genitive verbal noun of `করা` (`"of doing, to do"`).
- **`#087` `বেশী` (`R92`, `INFL(বেশি)`):** Sole sense `S0:[adv] too (excessively)` omits the primary quantifier/comparative sense `"more, much, many, a lot"` (direct antonym of `#190 কম`).
- **`#090` `বিভিন্ন` (`R95`):** `S0:[noun] variety` is an invalid noun sense ahead of `S1:[adj] various` and `S2:[adj] diverse`.
- **`#161` `বেশ` (`R177`):** Only has `S0:[noun] appearance` (Sanskrit *veṣa*) and `S1:[noun] good` (mis-tagged noun), omitting the dominant Persian-derived adverb/adjective `"quite, fairly, very; well, fine"`.
- **`#388` `বুঝতে` (`R474`):** Sole sense `S0:[verb] second-person familiar habitual/conditional past of বোঝা (bōjha)` omits the Rank-474 infinitive `"to understand"` (which exists only in `inflections`).
- **`#408` `গড়` (`R512`, `INFL(গড়ে)`):** Sole sense `S0:[noun] fort; fortress; moat` completely omits `"average, mean"` (making `গড়ে` `"on average"` display `"fort"`).
- **`#465` `পান` (`R600`):** Sole sense `S0:[noun] betel, betel leaf, paan` omits both the polite 2nd/3rd-person present of `পাওয়া` (`"gets, receives"`, present only in `inflections`, adjacent to `R601 পুরস্কার`) and `[noun] drinking`.

#### E. Factual mistranslations (`2`)

- **`#393` `দায়িত্ব` (`R486`):** Sole sense `S0:[noun] attempt, endeavour, effort, enterprise` is a direct Wiktionary copy-paste error from `#172 চেষ্টা` (`দায়িত্ব` means `"responsibility, duty, liability"`).
- **`#454` `বিক্রি` (`R584`):** Sole sense `S0:[noun] sale, purchase` erroneously includes its antonym `"purchase"` (`বিক্রি` means strictly `"sale, selling"`).

---

### 2. Wrong Part of Speech (`wrong_pos`: 7 / 500)

Zero senses have `NULL`, empty, or invalid POS tags DB-wide. Seven sampled entries fail the strict POS rubric:

| #Index | Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | ---: | --- | --- | --- |
| `#004` | R4 | `ও` | `character` (`The tenth character in the Bengali abugida`) | `conj` / `pron` |
| `#017` | R18 | `এ` | `character` (`The eighth character in the Bengali abugida.`) | `pron` |
| `#188` | R212 | `দেয়া` | `noun` (`Varendra form of দেওয়া`, contradicting verb target `দেওয়া`) | `verb` |
| `#253` | R292 | `পারি` | `name` (`Paris (the capital and largest city of France)`) | `verb` |
| `#256` | R295 | `সরকারি` | `noun` (`alternative spelling of সরকারী`, where `সরকারী` is `[noun] governmental`) | `adj` |
| `#347` | R410 | `ঐ` | `character` (`The ninth character in the Bengali abugida`) | `pron` / `adj` |
| `#359` | R426 | `ভোট` | `name` (`Bhutan (a country in South Asia, in the Himalayas)`) | `noun` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 5 / 500)

There are `0` orphaned inflections, `0` links to zero-sense lemmas, and `0` self-loops in `dictionary-bn.db`. However, **5 sampled entries** fail lemma/target resolution:

| #Index | Rank | Surface / Entry | Actual Resolution | Expected Resolution |
| --- | ---: | --- | --- | --- |
| `#133` | R140 | `হলো` → `ইচ্ছা হওয়া` *(bundle key `ইচ্ছা`)* | Winning `inflections` `rowid=4952` maps `হলো` to compound `ইচ্ছা হওয়া` (`[verb] to feel like`), ahead of `বৃষ্টি হওয়া` (`4953`) and `হল` (`4954`) | `হওয়া` (`[verb] to be, to become`) or `হল` |
| `#168` | R187 | `ফলে` → `ফলা` | Sole `inflections` `rowid=13006` maps `ফলে` (`"as a result"`) to `ফলা` (`participle,perfect`; `S0:[noun] blade, edge`), while `ফল` (`result, outcome`) lacks `ফলে` | `ফল` (`[noun] fruit; result, outcome`) or standalone `ফলে` (`[postp]`/`[adv]`) |
| `#232` | R269 | `সহ` → `সহা` | `inflections` `rowid=12813` maps postposition `সহ` (`"with, along with, including"`) to 2sg imperative of `সহা` (`"to tolerate"`), with `rowid=12814 -> সওয়া` | Dedicated standalone entry `সহ` (`[postp] with, along with`) |
| `#408` | R512 | `গড়ে` → `গড়` | Sole `inflections` `rowid=28037` maps `গড়ে` (`"on average"` / `"builds"`) to `গড়` (`[noun] fort; fortress; moat`), while `গড়` lacks `"average"` and `গড়া` (`build`) lacks `গড়ে` | `গড়` including `"average, mean"`, plus `গড়ে -> গড়া` (`[verb] build`) |
| `#499` | R653 | `আওয়ামী` | `S0:[name] clipping of বাংলাদেশ আওয়ামী লীগ` — target `বাংলাদেশ আওয়ামী লীগ` does not exist in `entries` (only `আওয়ামী লীগ` exists) | Valid existing target `আওয়ামী লীগ` or added entry `বাংলাদেশ আওয়ামী লীগ` |

*(Non-blocking base-lemma noise masked by `EXACT` lookup: `#001 না -> নাও [noun:boat]`, `#011 করা -> হরা`, `#024 হওয়া -> শসা/হোয়া [cucumber]`, `#069 তবে -> জ্বী [yes]`, `#196 তিন -> তিনি`, `#220 চায় -> চা`, `#242 হাত -> সাত [seven]`, `#348 গান -> গাওয়া`, `#373 বই -> বওয়া/বু`, `#392 চার -> চা`, `#401 পায় -> পা [leg]`, `#459 আসল -> আসা`.)*

---

### 4. Junk Entries (`junk_entry`: 1 / 500)

| #Index | Rank | Word | Actual | Expected |
| --- | ---: | --- | --- | --- |
| `#359` | R426 | `ভোট` | Sole sense is `[name] Bhutan (a country in South Asia, in the Himalayas)` — archaic proper noun completely lacking `"vote"` | `[noun] vote, ballot, election poll` |

Sample IPA coverage is **`92.60%` (`463 / 500`)**: only `37` sampled entries lack `ipa` (e.g., `#016 হবে`, `#042 দিয়ে`, `#043 করার`, `#053 নেই`, `#109 পরে`, `#121 ধরে`, `#127 তাঁর`, `#133 ইচ্ছা হওয়া`, `#161 বেশ`, `#179 কী`, `#188 দেয়া`, `#193 সদস্য`, `#227 সুযোগ`, `#228 অন্যান্য`, `#232 সহা`, `#233 সেটা`, `#253 পারি`, `#256 সরকারি`, `#265 দাবি`, `#282 লোক`, `#287 বাইরে`, `#323 নাই`, `#346 এরপর`, `#351 সাবেক`, `#366 সামাজিক`, `#372 প্রাথমিক`, `#403 যোগাযোগ`, `#409 পরিচিত`, `#417 তারপর`, `#426 পাকিস্তানের`, `#432 খুন`, `#443 জয়`, `#446 পাশে`, `#458 সাংবাদিক`, `#493 যৌন`, `#499 আওয়ামী`).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are clean NFC UTF-8, and zero sampled rows in `entries.word`, `entries.ipa`, `senses`, `inflections`, or `related_forms` contain `U+FFFD`, mojibake, HTML tags/entities, raw wiki markup, or bidi override controls (`U+202A`–`U+202E`, `U+2066`–`U+2069`).

- **Verified benign `entries.etymology` `U+2060` (`WORD JOINER`) hits (`4`):** Direct codepoint inspection of `#051 নয়` (`/\u2060naẇa, naẏa\u2060/`), `#082 দেখা` (`/\u2060dekkhati\u2060/`), `#087 বেশী` (`/\u2060wēš\u2060/`), and `#487 তুই` (`/\u2060taĩ\u2060/`) confirms every occurrence consists strictly of **paired `U+2060` characters wrapping slash transliterations `/\u2060...\u2060/`** emitted intentionally by Wiktionary's Lua modules to prevent line breaks adjacent to `/`.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-bn.txt` (`4,915` tokens from `wordfreq-bn`).
- **Raw top-500 direct-DB coverage:** **`90.8%`** (`454 / 500`: `380` `EXACT` + `74` `INFL` hits across `R1..R500`; **`46` unresolved**).
- **Breakdown of the `46` unresolved raw top-500 tokens:**
  - **Agglutinative / clitic-suffixed forms (`27`, `58.7%` of misses):**
    - **`25` recovered dynamically at runtime by `ReaderApp`'s `bn.morphology.clitics` (`languages/bn/manifest.ts`):** `R13 একটি`, `R43 একটা`, `R153 সালে`, `R160 সালের`, `R186 একই`, `R194 বছরের`, `R197 সরকারের`, `R203 হওয়ার`, `R208 হাতে`, `R217 যেখানে`, `R224 ধরনের`, `R260 সময়ে`, `R311 হয়নি`, `R335 যাওয়ার`, `R352 নিজেকে`, `R380 থাকার`, `R391 পুলিশের`, `R422 দুটি`, `R434 দিনের`, `R438 সময়ের`, `R441 অবশ্যই`, `R466 খুবই`, `R481 কিছুই`, `R487 নিজেদের`, `R497 থেকেই`. *(Note: `R311 হয়নি` peels to `হয়`, which itself leads with `[conj] either` at `S0` rather than `হওয়া`.)*
    - **`2` detached clitic suffixes (`entries` stores hyphenated `-টি`, `-তে`):** `R222 টি`, `R485 তে`.
  - **Genuine missing DB entries, verb inflections, or spelling variants (`19`, `41.3%` of misses):**
    - **`14` completely absent core words/particles:** `R137 তাহলে` (*then/so*), `R180 অনুষ্ঠিত` (*held/organized*), `R240 নাকি` (*or/whether*), `R284 প্রদান` (*giving/providing*), `R289 এসব` (*all these*), `R309 নেতা` (*leader*), `R338 স্থানীয়` (*local*), `R344 নিহত` (*killed*), `R350 অবস্থান` (*position/location*), `R435 নি` (standalone negative-perfect marker; neither `নি` nor `-নি` is in `entries`), `R442 উল্লেখ` (*mention*), `R452 পুরো` (*whole/entire*), `R460 আহত` (*injured*), `R461 উন্নয়ন` (*development*).
    - **`3` missing verb inflections/variants of existing verbs:** `R89 গেছে` (Chalita contracted 3sg present perfect of `যাওয়া`; only `গিয়েছে` is indexed), `R215 দেখুন` (2nd-person polite imperative of `দেখা`; only `দেখেন` is indexed), `R447 ছিলো` (*o-kar* spelling variant of `#029 ছিল`).
    - **`2` missing orthographic variants of existing headwords:** `R411 কারন` (`#117 কারণ`), `R430 ওপর` (`#111 উপর`).

---

## Full-DB Structural & Encoding Health

Across all `10,099` entries, `16,059` senses, `40,039` inflections, and `5,911` related forms in `dictionary-bn.db`:

| Check | Count | Notes |
| --- | ---: | --- |
| `entries` with `rank IS NOT NULL` | `0` | Unranked DB (`ORDER BY i.rowid` on tie-breaks) |
| Zero-sense entries / empty gloss / `NULL` POS | `0` / `0` / `0` | Clean relational schema integrity |
| Orphaned / zero-sense-target / self-loop / `table-tags` inflections | `0` / `0` / `0` / `0` | Clean link targets DB-wide |
| `error-unrecognized-form` / `form` / `canonical` / `alternative` inflections | `0` / `5` / `24` / `3,747` | `0` `error-*` tags; `5` bare `form` rows |
| `entries` missing `ipa` (`NULL` or empty) | `2,706` (`26.79%`) | `73.21%` DB-wide IPA coverage (`92.60%` in top 500) |
| `entries.word` with linguistic `ZWNJ`/`ZWJ` | `17` | Valid Bengali virama+ZWNJ (`্‌`, e.g., `বন্‌ধ`) and `র‍্য` (`র‍্যনেসঁস`), `100%` NFC |
| `entries.etymology:control_or_invisible` | `69` | `68` `U+2060` (`66` benign paired `/⁠...⁠/`, `2` unpaired outside top 500: `হুঁশ`, `দেও`) + `1` `U+2069` (`তনিমা`) |
| `senses.gloss:control_or_invisible` (outside top 500) | `4` | Paired `U+2060` `/⁠...⁠/` in `একাডেমী`, `ব্যাংক`, `জিন্দেগী`, `ভিসি` |
| `entries.non_target_script` / `punct_or_digit_only` / `senses.boilerplate` | `6` / `1` / `1` | `sn`, `ॐ`, `কি.`, `চৌ.`, `জ.`, comma proverb `হাতির কাঁধে...`; `⁕` (`punct`); `হ্ণ: See হ্ণ/হ্ন` |

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-bn.txt` and rank/curate top-500 `senses`:**
   - Rank top-5,000 Bengali headwords in `entries.rank` and block compound light-verb tables (`ইচ্ছা হওয়া`, `বৃষ্টি হওয়া`) from capturing simple verb forms (`#133 হলো -> হওয়া` instead of `ইচ্ছা হওয়া`).
   - Reorder merged `senses` to demote letter names (`#004 ও`, `#017 এ`, `#347 ঐ`), archaic/Sanskritic/dialectal homographs (`#010 হয়`, `#051 নয়`, `#091 শেষ`, `#272 পরিবর্তন`, `#284 অনুযায়ী`, `#301 সম্ভব`, `#313 চান`, `#358 বার`, `#405 আলী`, `#432 খুন`, `#436 রায়`), bound morphological descriptors (`#060 তা`, `#080 তো`), and archaic proper-noun hijacks (`#253 পারি`).
   - Fix factual Wiktionary errors and missing core senses (`#043 করার`, `#087 বেশী`, `#090 বিভিন্ন`, `#161 বেশ`, `#188 দেয়া`, `#256 সরকারি`, `#359 ভোট`, `#388 বুঝতে`, `#393 দায়িত্ব`, `#408 গড়`, `#454 বিক্রি`, `#465 পান`), add `'rarh'`/`'varendra'`/`'চলিত'` handling (or inline glosses) for `#068 হিসেব` / `#188 দেয়া`, and link `#499 আওয়ামী` to existing `আওয়ামী লীগ`.
2. **Close the `19` missing core top-500 vocabulary/inflection/variant gaps in `scripts/curated-entries/bn.json` (or upstream):**
   - Add entries for the `14` missing core words (`তাহলে`, `অনুষ্ঠিত`, `নাকি`, `প্রদান`, `এসব`, `নেতা`, `স্থানীয়`, `নিহত`, `অবস্থান`, `নি`, `উল্লেখ`, `পুরো`, `আহত`, `উন্নয়ন`), standalone postpositions/locatives (`সহ`, `ফলে -> ফল`), missing Chalita verb forms (`গেছে -> যাওয়া`, `দেখুন -> দেখা`, `ছিলো -> ছিল`), and orthographic aliases (`কারন -> কারণ`, `ওপর -> উপর`, `বেশি` as primary headword alongside `বেশী`).
3. **Strip stray `\p{Cf}` invisible controls in `scripts/build-dictionary.ts`:**
   - Strip `U+2060` (`WORD JOINER`) and `U+2069` (`POP DIRECTIONAL ISOLATE`) from `entries.etymology` (`69` rows) and `senses.gloss` (`4` rows), and filter the `7` non-target/punctuation artifacts (`sn`, `ॐ`, `⁕`, etc.).
