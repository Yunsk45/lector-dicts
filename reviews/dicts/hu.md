# Hungarian (`hu`) Dictionary Quality Audit

- **Language:** Hungarian (`hu`)
- **Release tag:** `dict-hu-2026-11-13`
- **SHA-256:** `fdbaf99c6521f525bc2450eb6138d2ba61e2759321f460d87597270fcca8c401`
- **File size:** `244.11 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Hungarian.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `72,565` entries · `90,875` senses · `1,978,780` inflections · `32,391` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-hu.txt` (cutoff rank `R525`: `498` `EXACT` + `2` `INFL` matches)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **19 / 500** | Distinct sampled entries with `≥ 1` defect (`2` overlap two categories) |
| **Sample defect rate** | **3.80%** (`3.8%`) | 95% Wilson CI: **[2.45%, 5.86%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **18 / 500** (`3.60%`) | Letter/surname hijacks (`a`, `magyar`), case/participle pointers burying adverbs/postpositions/conjunctions, archaic/rare `S0`s (`áll`, `képes`, `számos`), omitted `elő`, mangled `os` |
| 2. `wrong_pos` | **2 / 500** (`0.40%`) | `#001 a` (`character` on article) and `#030 magyar` (`name` surname on core ethnonym/adj/noun) |
| 3. `broken_lemma_or_inflection_link` | **1 / 500** (`0.20%`) | Unranked `rowid` inflection tie-break `#174 jobban -> jobb` (`inessive`) ahead of `jól` (`comparative`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word artifacts, foreign-section leaks, boilerplate-only stubs, or garbage IPAs in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray control chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **95.4%** (`477 / 500`) | `475` exact hits + `2` inflection hits; `23` unresolved (`13` hyphen-split Hungarian suffixes, `5` English leaks, `5` missing abbreviations/units/numerals) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `a` at `R1` through `#500` `napon` at `R525`) of `/tmp/lector-dict-audit/bundles/hu-top500.txt`, drawn sequentially from `scripts/coverage-corpus-hu.txt` (`4,982` tokens from `wordfreq-hu`, Hungarian alphabet + hyphen), skipping `25` unresolved tokens through rank `525` (`23` in `R1..R500` plus `R504 en` and `R509 http`, with `0` duplicate-lemma skips). `498` entries matched via `EXACT` headword lookup and `2` via `INFL` (`#219 R226 dr -> dr.`, `#463 R485 től -> tesz`).
- **Direct SQLite verification:** Every line `#001`–`#500` was read manually, and all multi-POS entries, `form-of` targets, IPAs, `etymology`, `related_forms`, and incoming/outgoing `inflections` rows (ordered by `(e.rank IS NULL), e.rank, i.rowid`) were inspected via read-only `sqlite3 -readonly` / `bun:sqlite` queries against `/tmp/lector-dict-audit/dbs/dictionary-hu.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`LETTER_OR_CHAR_S0` (`16` flagged):** Only **`#001 a`** (`R1`, definite article `"the"`) is a defect, hijacked by `[character]` at both `S0` and `S0.pos`. The remaining `15` single-letter corpus tokens (`#070 i`, `#085 t`, `#136 c`, `#195 d`, `#200 n`, `#252 x`, `#253 b`, `#268 v`, `#273 l`, `#281 p`, `#325 k`, `#344 h`, `#409 o`, `#423 u`, `#482 g`) are not standalone Hungarian words (entering `wordfreq-hu` from abbreviations, units, or hyphenated expressions like *e-mail*, *C-vitamin*, *B-terv*, *i.sz.*), carry accurate Hungarian `[character]` glosses, and were **not** flagged (`#063 s` `"and"`, `#068 e` `"this"`, and `#206 m` `"meter"` already lead with their genuine lexical senses).
  - **`PROPER_NOUN_S0` (`5` flagged):** `#075 budapest`, `#213 magyarország`, `#274 lászló`, and `#286 magyarországon` (plus unflagged `#295 istván`, `#353 jános`, `#368 péter`, `#389 ferenc`, `#403 európa`, `#469 budapesten`, `#479 tamás`) are genuine top-500 Hungarian proper nouns without competing common-word senses and were **not** flagged. Only **`#030 magyar`** (`[name] a surname originating as an ethnonym` ahead of `[adj]`/`[noun] Hungarian`) is flagged under both Categories 1 and 2.
  - **`FORM_OF_MISSING_TARGET` (`2` flagged):** `#171 mind` (`"all of it, all of them..."`) is a regex false positive (`"all"` is not a grammatical headword) and is valid. **`#202 os`** (`"abbreviation of Englishoperating system"`) is a genuine mangled template-concatenation defect and is flagged under Category 1.
  - **`ABBREV_S0` (`2` flagged) & `JUNK_NON_TARGET_SCRIPT` (`1` flagged):** `#220 ft` (`abbreviation of forint`) cleanly targets existing `forint`, and **`#219 dr.`** (`INFL(dr) -> dr.`, `[ˈdoktor]`, `[noun] Dr (doctor)`) is a legitimate standard Hungarian title abbreviation flagged by `extract.ts` solely for its trailing period (`0` junk defects).
  - **Valid dual-POS / polysemous entries excluded:** High-frequency words whose `S0` is a genuine, living modern Hungarian meaning—including `#005 hogy` (`[adv] how?` before `[conj] that`), `#006 egy` (`[num] one` before `[article] a, an`), `#008 de` (`[adv] how!, very much` before `[conj] but`), `#022 ki` (`[adv] out` before `[pron] who`), `#026 mint` (`[adv] as, how` before `[conj] than`), `#035 mi` (`[pron] we` before `[pron] what?`), `#077 igen` (`[adv] quite, very` before `[intj] yes`), `#088 hát` (`[noun] back` before `[intj] well`), `#169 este` (`[adv] in the evening` before `[noun] evening`), `#191 pont` (`[adv] exactly` before `[noun] point`), `#192 viszont` (`[adv] same to you` before `[conj] however`), `#285 fél` (`[verb] to fear` before `[num] half`), `#303 értem` (`[pron] for me` before `[verb] I understand`), `#407 ment` (`[verb] to save/rescue` before `3sg past of megy`), `#417 kormány` (`[noun] steering wheel` before `government`), `#421 szóló` (`[adj] solo` before `present participle of szól`), and `#464 ugyan` (`[adv] I wonder...` before `[conj] although`)—plus valid active participles (`#189 következő`, `#242 élő`, `#326 különböző`, `#465 álló`) and productive demonstrative/quantitative case forms (`#073 azért`, `#094 arra`, `#095 ezért`, `#111 kicsit`, `#115 erre`, `#148 ezen`, `#234 azon`, `#259 sokat`, `#292 eddig`, `#298 mire`, `#329 többet`, `#342 addig`, `#456 egyet`) were **not** counted as defects.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 18 / 500)

Zero entries have `0` senses or empty glosses, and all colon headers (`#271 készült` `S1`) expand cleanly at subsequent senses. However, **18 entries** fail at `sort_order = 0` because `entries.rank = NULL` (`sensesRanked = false`) preserves raw Wiktionary alphabetical POS and historical sense ordering:

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `a` | `[character] The first letter of the Hungarian alphabet, called a...` (`S1 [article] the`) | `[article]` `the` |
| `#030` | 30 | `magyar` | `[name] a surname originating as an ethnonym` (`S1–S3 [adj]/[noun] Hungarian`) | `[adj]` `Hungarian, Magyar` / `[noun]` `Hungarian` |
| `#071` | 72 | `miért` | `[pron] causal-final singular of mi` (links to `mi` `"we"`; `S1 [adv] why`) | `[adv]` `why` |
| `#138` | 141 | `mivel` | `[pron] instrumental singular of mi` (links to `mi` `"we"`; `S1 [conj] as (because)`) | `[conj]` `because, since, as` |
| `#154` | 158 | `illetve` | `[verb] adverbial participle of illet` (`S1–S2 [conj] or, and / or rather`) | `[conj]` `and/or; or rather, that is to say` |
| `#173` | 177 | `áll` | `[noun] chin` (`S1–S12 [verb] to stand`) | `[verb]` `to stand` |
| `#202` | 209 | `os` | `[noun] abbreviation of Englishoperating system` (mangled template concatenation) | `[noun]` `abbreviation of operating system (OS)` |
| `#204` | 211 | `szóval` | `[noun] instrumental singular of szó` (`S1 [adv] in other words`, `S2 [intj] so, well`) | `[adv]`/`[intj]` `so, well; in other words` |
| `#210` | 217 | `alapján` | `[noun] superessive of alapja` (2-hop pointer; `S1–S2 [postp] based on, by`) | `[postp]` `based on, according to, on account of` |
| `#216` | 223 | `például` | `[noun] essive-modal singular of példa` (`S1 [adv] for example, for instance`) | `[adv]` `for example, for instance` |
| `#246` | 255 | `közben` | `[noun] inessive singular of köz` (`gap`; `S1 [postp] during`, `S2–S3 [adv] meanwhile`) | `[postp]` `during` / `[adv]` `meanwhile` |
| `#254` | 263 | `egyre` | `[num] sublative singular of egy` (`S1–S2 [adv] continually / increasingly, more and more`) | `[adv]` `increasingly, more and more, continually` |
| `#302` | 312 | `végre` | `[noun] sublative singular of vég` (`S1 [adv] at last`) | `[adv]` `at last, finally` |
| `#309` | 322 | `képes` | `[adj] formed, shaped` (`S1` `similar`; `S3` `illustrated`; `S4–S5` `capable of, able to`) | `[adj]` `capable of, able to` |
| `#361` | 377 | `elő` | `[noun] fore, forepart (... see elő-)` (sole sense; omits detached verbal prefix `"forward/forth"`) | `[adv]`/`[prefix]` `forward, forth, out` (`elő-`) |
| `#418` | 437 | `mennyire` | `[pron] sublative singular of mennyi` (`S1 [adv] to what extent, how much, how`) | `[adv]` `to what extent, how much, how` |
| `#420` | 439 | `számos` | `[adj] with number/numeral` (`S1 [adj] numerous, many, a number of, several`) | `[adj]` `numerous, many, several` |
| `#476` | 498 | `múlva` | `[verb] adverbial participle of múlik` (`S1 [postp] in …… (after ... time)`) | `[postp]` `in ... / after (a given amount of time)` |

*(Downstream impact: `#001 a` ships letter-name IPA `[ɒː]` rather than unstressed definite-article `[ɒ]`. Because `#173 áll` opens with `[noun] chin`, `#465 álló` (`S0: present participle of áll`) also displays `[noun] chin` when resolving `áll`, and because `#035 mi` leads with `"we"` ahead of `"what?"`, `#062 mit`, `#071 miért`, `#138 mivel`, and `#298 mire` link via `of mi` to `"we"`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 2 / 500)

Two top-30 Hungarian entries carry a non-lexical `S0.pos` (`character` or `name`) due to alphabet-letter and surname hijacks. Zero entries in the sample (or DB) have `NULL`, empty, or invalid POS values, and zero entries have a POS contradicting `S0.gloss` (the remaining 16 Category 1 entries carry valid lexical POS tags matching their hijacking `S0` homograph or etymological pointer and are counted under Category 1 only).

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `a` | `[character]` (`The first letter of the Hungarian alphabet, called a and written in the Latin script.`) | `article` (`the`) |
| `#030` | 30 | `magyar` | `[name]` (`a surname originating as an ethnonym`) | `adj` / `noun` (`Hungarian`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 1 / 500)

There are `0` orphaned `inflections` rows, `0` links to zero-sense entries, `0` self-loops, and `0` broken `form-of` targets on valid inflections in the top 500. However, **1** genuinely inflected surface form resolves to the wrong winning `inflections` lemma under `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`:

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#174` | 178 | `jobban` | `rowid=73844 -> jobb (inessive,singular)` (`[adj] comparative degree of jó`, i.e., `"in a better one"`) ahead of `jól` (`rowid=73845`, `comparative`) and `nagyon` (`rowid=73846`, `comparative`) | `jól` (`[adv] well, fine`) |

*(Notes: `#463 R485 INFL(től) tesz` enters the sample because `wordfreq-hu` splits hyphenated ablative suffix `-től` (`"from"`, stored at `-től`), which collides with an archaic 19th-century 2sg narrative-past form `től` of `tesz` (`"to do"`); because `től` is a genuine conjugated form of `tesz` in Wiktionary's table, it is not counted as a broken link. Similarly, `#336 korábban -> korán` targets the true adverb lemma `korán` `"early"`, though `korán` itself opens with `[name] Qur'an` at `S0`. Noisy incoming `inflections` rows on non-inflected base headwords—such as `#029 mert -> mer`, `#088 hát -> há`, `#143 ellen -> ell`, `#190 magam -> magát`, `#262 jelent -> jelen`, `#278 óra -> ó`, `#279 ők -> eszik`, `#319 munka -> dolgozik`, `#324 bele -> bel`, `#349 reggel -> reg`, `#377 ért -> ér`, `#382 hét -> hé`, `#425 alig -> al`, `#441 család -> csal`, and `#462 tart -> tar`—are masked at lookup by `EXACT` matching.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a genuine Hungarian word, proper noun, standard abbreviation (`#219 dr.`, `#220 ft`, `#202 os`), or `wordfreq` single-letter corpus fragment with valid IPA (`500 / 500`, `100%` IPA coverage in the top 500).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are clean NFC UTF-8, and zero sampled rows across `entries` (`word`, `ipa`, `etymology`), `senses` (`pos`, `gloss`), `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML tags/entities, raw wiki markup, or stray control characters. *(One top-500 entry, `#238 hosszú`, contains harmless Wiktionary Lua IPA `U+2060` WORD JOINER characters around `/⁠χosa⁠/` inside `entries.etymology`, matching the cross-language convention of treating `/⁠...⁠/` joiners in etymologies as non-defective formatting.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-hu.txt` (`4,982` tokens from `wordfreq-hu`, filtered to `[a-záéíóöőúüű-]+`).
- **Raw top-500 coverage:** **95.4%** (`475` `EXACT` hits + `2` `INFL` hits = `477 / 500` resolved; `23` unresolved).
- **Breakdown of the `23` unresolved raw tokens in `R1..R500`:**
  1. **Hyphen-stripped Hungarian suffixes (`13`):** `R41 es`, `R94 ben`, `R146 ban`, `R244 as`, `R249 re`, `R266 ig`, `R313 án`, `R362 on`, `R395 et`, `R410 nak`, `R456 tól`, `R471 ra`, and `R499 nek`. Every one of these exists in `entries` with a leading hyphen (`-es`, `-ben`, `-ban`, `-as`, `-re`, `-ig`, `-án`, `-on`, `-et`, `-nak`, `-tól`, `-ra`, `-nek`), entering `wordfreq-hu` when numbers, symbols, or acronyms with hyphenated suffixes (*2010-ben*, *10%-os*, *5-én/20-án*, *3-as*, *Kft-nek*, *Budapest-re*) are split on `-` or `%`. (Note: `#202 os` and `#463 től` arise from the same corpus-splitting pattern.)
  2. **English corpus leaks (`5`):** `R105 the`, `R194 of`, `R195 in`, `R318 new`, and `R476 and` (plus `R504 en` and `R509 http` in `R501..R525`).
  3. **Genuine missing Hungarian units, numerals, and dotless abbreviations (`5`):** `R185 km` (kilometer), `R409 mm` (millimeter), `R348 ii` (Roman numeral II), `R317 kb` (stored only as punctuated `kb.`), and `R364 pl` (stored only as punctuated `pl.`).
- **IPA coverage in sample:** `500 / 500` (`100.0%`) carry non-NULL IPA.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `72,565` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` inflections pointing to zero-sense entries, `0` self-loop `inflections`, `0` `table-tags`/`inflection-template` rows, and `0` dangling colon headers lacking a same-POS follow-up sense.
- **Inflection extraction quality (`1,978,780` rows):**
  - **`724,185` (`36.6%`) unrecognized/bare-form rows:** `724,159` `error-unrecognized-form` + `26` bare `form` rows, plus `40` `canonical` rows (`0` `error-unknown-tag` rows). Across Hungarian verb paradigms (`{{hu-conj}}`), `wiktextract` systematically emits shifted person/tense labels alongside `error-unrecognized-form` (e.g., 1sg `tudom`, `megyek`, `mondom` tagged `second-person,singular`; 3sg `tudja`, `mondja`, `mert`, `lett` tagged `first-person,plural`; `tesz` even carries a stray punctuation artifact `volt. -> tesz`).
  - **`17` raw template-parameter rows (`inflections.form:wiki_markup`):** Unexpanded `{{{3}}}`, `{{{192}}}`, and `{{{98-pot}}}` artifacts on `kaput`, `emír`, `eszik`/`megeszik`/`esz`/`összeeszik`, and `megőriz`.
- **IPA coverage DB-wide:** `67,676 / 72,565` (`93.26%`) carry non-NULL IPA (`4,889` entries lack IPA).
- **Full-DB encoding & markup scan (none in top-500 sample):**
  - `0` `U+FFFD`, `0` unpaired UTF-16 surrogates, `0` non-NFC `entries.word` keys, and `0` HTML/wiki markup leaks across `senses`.
  - `entries.etymology:wiki_markup` (`1` entry): `megkéri a kezét` contains raw `[[ask for someone's hand in marriage|...]]`.
  - `entries.etymology:control_or_invisible` (`49` automated hits): `98` `U+2060` (WORD JOINER) formatting characters inside `/⁠...⁠/` etymology transliterations, `2` `U+034F` (CGJ) in `szintagma` (`*tat͏̌t͏̌ō`), and `723` literal `\n` (`U+000A`) multi-line etymology trees.
- **`related_forms` extraction noise (`32,391` rows):** `29` literal table-coordinate artifacts (`c1c2`), `38` digit-only strings (`"3"`), `219` trailing-digit footnote keys, and `550` parenthesized forms (e.g. `alá(ja)2`, `elé(je)2`, `felé(je)2` on postpositions `#060 szerint`, `#081 alatt`, `#084 miatt`, `#087 által`, `#106 előtt`, `#232 óta`, `#246 közben`, `#272 közül`, `#305 felé`, `#497 körül`).
- **Full-DB junk / non-word scan (none in top-500 sample):**
  - `entries.non_target_script` (`243` entries, mostly valid abbreviated words `pl.`, `kb.`, `dr.`, `etc.`, `nov.` and hyphen/combining-mark stubs like `◌̈`), `entries.punct_or_digit_only` (`4` entries: `–`, `@`, `1.`, `-∅`), and `senses.boilerplate` (`3` entries: `szükség`, `-sz`, `lásd`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-hu.txt` and rank `senses` (resolves 17 of 19 sampled defects):**
   - Rank core modern lexical entries and function-word POS groups (`article`, `adj`/`noun`, `conj`, `adv`, `postp`, `verb`) ahead of `[character]` (`#001 a`), surnames (`#030 magyar`), archaic/rare literal senses (`#173 áll`, `#309 képes`, `#420 számos`), and bare grammatical case/participle pointers (`#071 miért`, `#138 mivel`, `#154 illetve`, `#204 szóval`, `#210 alapján`, `#216 például`, `#246 közben`, `#254 egyre`, `#302 végre`, `#418 mennyire`, `#476 múlva`), as well as `korán` (`early` ahead of `Qur'an`) and `#035 mi` (`what?` alongside `we`).
   - Populating `entries.rank` also resolves the `#174 jobban -> jól` `inflections` tie-break collision ahead of `jobb`.
2. **Fix extraction & lookup gaps in `scripts/build-dictionary.ts` and `api/src/lib/lookup/lang/hu.ts`:**
   - Merge or cross-link the detached verbal prefix `elő-` (`forward, forth, out`) onto standalone `#361 elő`, and fix missing whitespace/language-tag expansion in `abbreviation of Englishoperating system` on `#202 os`.
   - Clean the `17` unexpanded `{{{...}}}` rows and `volt. -> tesz` in `inflections`, fix the `{{hu-conj}}` cell-shift / `error-unrecognized-form` labeling (`724,185` rows, including deprioritizing archaic `től -> tesz`), strip template artifacts (`c1c2`, `"3"`, `alá(ja)2`) from `related_forms`, and clean `[[...]]` in `megkéri a kezét`.
   - Add dotless aliases for common abbreviations (`kb` -> `kb.`, `pl` -> `pl.`), add common metric/Roman entries (`km`, `mm`, `ii`), and filter or annotate hyphen-split suffixes (`-es`, `-ben`, `-ban`, etc.) in corpus generation / lookup.
