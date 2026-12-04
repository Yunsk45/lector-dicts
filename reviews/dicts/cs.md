# Czech (`cs`) Dictionary Quality Audit

- **Language:** Czech (`cs`)
- **Release tag:** `dict-cs-2026-11-13b`
- **SHA-256:** `e57c5396a6cf9f7209dde511bc2cd788962864a70264b37afe5cf8f84e1068e3`
- **File size:** `55.38 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Czech.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `68,780` entries · `88,939` senses · `442,574` inflections · `17,271` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-cs.txt` (cutoff rank `R522`: `486` `EXACT` + `14` `INFL` matches)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **15 / 500** | Distinct sampled entries with ≥1 defect (`3` overlap two categories) |
| **Sample defect rate** | **3.00%** (`3.0%`) | 95% Wilson CI: **[1.83%, 4.89%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **13 / 500** (`2.60%`) | Character/abbreviation/letter-name and minor-homograph hijacks at `S0` |
| 2. `wrong_pos` | **2 / 500** (`0.40%`) | `#001 a` (`character` on conjunction) and `#229 práci` (`verb` contradicting noun gloss) |
| 3. `broken_lemma_or_inflection_link` | **3 / 500** (`0.60%`) | Unranked `rowid` inflection tie-breaks (`je -> ona`, `letech -> let`, `celou -> cela`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, boilerplate-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **98.8%** (`494 / 500`) | `471` exact hits + `23` inflection hits; `6` unresolved (`1` English leak, `1` `-li` clitic, `4` missing tokens) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` entries (`#001` `a` at `R1` through `#500` `potom` at `R522`) in `cs-top500.txt`, drawn from `scripts/coverage-corpus-cs.txt` (`4,982` tokens from `wordfreq-cs`), skipping `6` unresolved raw tokens (`usa`, `the`, `km`, `např`, `nemůže`, `li`) and `16` duplicate tokens resolving to already-sampled lemmas (`486` `EXACT` + `14` `INFL` = `500` distinct entries).
- **Direct SQLite verification:** Every entry `#001`–`#500` was reviewed line-by-line, and all multi-POS entries, multi-sense entries, `form-of` targets, IPAs, `etymology`, `related_forms`, and incoming `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were inspected read-only against `/tmp/lector-dict-audit/dbs/dictionary-cs.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`51` flagged):** All `51` flagged entries (e.g., `#040 které`, `#051 byla`, `#058 toho`, `#062 která`, `#088 své`, `#107 všechny`, `#126 české`, `#233 věci`, `#486 hodiny`, `#499 místa`) plus unflagged `#316 dobré` `S1` are valid multi-row Wiktionary `inflection of <lemma>:` headers immediately followed by `S1+` grammatical tags under the same POS, with existing target lemmas (`0` colon defects).
  - **`FORM_OF_MISSING_TARGET` (`2` flagged):** Both `#424 ním` (`instrumental of on and ono (after a preposition)`) and `#471 byste` (`plural, second person of conditional auxiliary of být; would`) are valid multi-word grammatical descriptions whose base lemmas (`on`, `ono`, `být`) exist in `entries` with full senses (`0` missing-target defects).
  - **Single-letter corpus tokens & proper nouns/initialisms:** Eight single-letter tokens that are not standalone Czech words (`#269 m`, `#281 d`, `#331 c`, `#388 b`, `#427 p`, `#433 e`, `#460 č`, `#492 t`, arising from corpus splitting of abbreviations/units like *m²*, *č.*, *t.j.*, *e-mail*) carry accurate Czech-alphabet `[character]` definitions and were **not** flagged—unlike `#001 a`, where `[character]` buries the #1 Czech conjunction `"and"`. Genuine proper nouns and standard national/currency symbols (`#118 praha`, `#202 kč`, `#221 praze`, `#251 čr`, `#405 jan`, `#416 prahy`, `#431 brno`, `#454 eu`, `#466 petr`) and valid polysemous/dual-POS words with living primary meanings at `S0` (`#002 se`, `#006 to`, `#017 pro`, `#038 má`, `#041 ty`, `#069 tu`, `#090 asi`, `#096 ti`, `#116 třeba`, `#159 jí`, `#161 možná`, `#190 stále`, `#210 lidi`, `#283 navíc`, `#286 prosím`, `#367 září`, `#415 ovšem`, `#453 druhý`, `#486 hodiny`) were likewise **not** flagged.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 13 / 500)

Zero entries have missing senses or empty glosses, and all 51 colon-header entries expand cleanly at `S1+`. However, **13 high-frequency entries** fail at `sort_order = 0` because `sensesRanked = false` preserves Wiktionary section/etymology ordering, letting letter names, calendar abbreviations, and rarer noun/adjective/interjection homographs bury dominant Czech words.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `a` | `[character] The first letter of the Czech alphabet, written in the Latin script.` (`S1 [conj] and`) | `[conj] and` |
| `#005` | 5 | `je` | `[pron] accusative of oni /ony /ona` (`S1 [verb] 3sg present indicative of být`) | `[verb] third-person singular present indicative of být` (`is`) |
| `#024` | 24 | `po` | `[noun] abbreviation of pondělí (“Monday”)` (`S1–S4 [prep] after / along / across...`) | `[prep] after; along / across` |
| `#078` | 78 | `let` | `[noun] flight (the act of flying)` (`S1 [noun] genitive plural of léto`) | `[noun] genitive plural of léto` (`years`, e.g., *pět let*) |
| `#083` | 83 | `bez` | `[noun] elder (bush of genus Sambucus)` (`S1 [prep] without`) | `[prep] without` |
| `#129` | 129 | `proti` | `[noun] con (disadvantage)` (`S1–S2 [prep] against / opposite`) | `[prep] against; opposite` |
| `#203` | 204 | `letech` | `[noun] locative plural of let` (`flights`; `S1 [noun] locative plural of léto`) | `[noun] locative plural of léto` (`years`, e.g., *v letech*) |
| `#220` | 221 | `myslím` | `[noun] dative plural of mysl` (`to minds`; `S1 [verb] 1sg present of myslet`) | `[verb] first-person singular present indicative of myslet` (`I think`) |
| `#222` | 223 | `té` | `[noun] The name of the Latin script letter T/t.` (`S1` `tea`; `S2 [pron] fem. gen/dat/loc sg of ten`) | `[pron] singular feminine genitive/dative/locative of ten` |
| `#224` | 225 | `kolem` | `[noun] instrumental singular of kolo` (`by wheel/bicycle`; `S1–S4 [adv]/[prep] around`) | `[prep]` / `[adv] around; past; about` |
| `#254` | 255 | `dál` | `[noun] a great distance` (`S1 [adv] further`) | `[adv] further` |
| `#372` | 379 | `jej` | `[intj] oh, gosh (expression of surprise)` (`S1–S2 [pron] sg gen/acc of on / ono`) | `[pron] singular genitive/accusative of on / ono` (`him / it`) |
| `#376` | 383 | `něm` | `[adj] short masculine singular of němý` (`mute`; `S1 [pron] locative sg of on / ono`) | `[pron] locative singular of on and ono (after a preposition)` |

*(Downstream impact: Because `#005 je` opens with `accusative of oni /ony /ona` rather than `být` `"is"`, `#425 ně` (`S0: alternative form of je ...`) also surfaces that pronoun gloss when previewing `je`. Meanwhile, `#025 by` `S0` is valid, though secondary `S1` has a stray leading semicolon `"; would"`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 2 / 500)

Two top-500 entries have an invalid or hijacked `S0.pos`: one non-lexical `character` tag replacing the #1 Czech conjunction, and one direct POS-vs-gloss contradiction tagging a noun case inflection as `verb`. Zero entries in the sample (or DB) have `NULL` or empty POS values. *(Entries whose `S0.pos` is a valid lexical `noun`, `adj`, or `intj` matching a hijacking homograph—including `#024 po` `[noun] abbreviation of pondělí` and `#222 té` `[noun] The name of the Latin script letter T/t.`—are counted under Category 1 only per the POS rubric.)*

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `a` | `[character]` (`The first letter of the Czech alphabet, written in the Latin script.`) | `conj` (`and`) |
| `#229` | 230 | `práci` | `[verb]` (`dative/accusative/locative singular of práce`) | `noun` (`práce` = `work`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 3 / 500)

There are `0` orphaned `inflections` rows, `0` links to zero-sense entries, `0` self-loops, and `0` broken `form-of` targets in the sample (all 14 `INFL`-matched sample tokens—`všech`, `česká`, `oblasti`, `možné`, `světě`, `některé`, `rámci`, `ceny`, `vlády`, `firmy`, `začal`, `jedná`, `republiky`, `chtějí`—also resolve to the right lemma). However, because `entries.rank` is `NULL` across all `68,780` entries, `selectInflectionLemma` (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`) resolves ties strictly by insertion `rowid` and picks a wrong or secondary homograph lemma ahead of the primary lemma on **3** inflected surface forms:

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#005` | 5 | `je` | `rowid=4301 -> ona (accusative,plural)` (`[pron] she`) ahead of `být` (`rowid=4305`) | `být` (`[verb] to be` -> `"is"`) |
| `#203` | 204 | `letech` | `rowid=1125 -> let (locative,plural)` (`[noun] flight`) ahead of `léto` (`rowid=1126`) | `léto` (`[noun] summer / year`) |
| `#332` | 337 | `celou` | `rowid=14182 -> cela (instrumental,singular)` (`[noun] prison cell`) ahead of `celý` (`rowid=14183`) | `celý` (`[adj] whole`) |

*(Note: Acceptable competing/synonymous links—`#002 se -> s (alternative)` ahead of `sebe` where `s` is itself a top-10 Czech word, `#122 všechno -> vše` / `#191 vše -> všechno` ahead of `všechen`, and `#385 zemi -> zem` ahead of `země`—are not counted as broken links, nor are noisy incoming `inflections` rows masked by `EXACT` lookup on non-inflected base lemmas such as `#237 vy -> vo`, `#017 pro -> prosinec`, `#026 už -> úžit`, `#054 ani -> an`, `#056 při -> přít`, `#064 ne -> neděle`, `#133 jeden -> jíst`, `#171 tři -> třít`, `#234 opět -> opěvovat`, `#235 vlastní -> vlastnit`, `#253 dobrý -> dobro`, `#254 dál -> dít`, `#283 navíc -> navit`, `#321 ráno -> rána`, `#334 kolik -> kolika`, `#401 třetí -> třetit`, and `#428 půl -> půla`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a genuine Czech word, proper name/initialism, currency symbol, or `wordfreq` single-letter corpus fragment with valid English glosses.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are clean NFC UTF-8, and zero sampled rows across `entries` (`word`, `ipa`, `etymology`), `senses` (`pos`, `gloss`), `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML tags/entities, raw wiki markup, or stray control/invisible characters. *(See Structural Health for 9 `U+2060`/`U+00AD` etymologies outside the top 500 and 2 `related_forms` rows ending in a footnote digit.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-cs.txt` (`4,982` tokens from `wordfreq-cs`).
- **Raw top-500 coverage:** **98.8%** (`471` `EXACT` hits + `23` `INFL` hits = `494 / 500` resolved; `6` unresolved).
- **Unresolved tokens (`6`):**
  1. `R298 usa` — Missing international/country acronym (`USA` absent from `entries`; `spojené státy`, `čr`, `eu` exist).
  2. `R341 the` — English definite article leak in `wordfreq-cs`.
  3. `R421 km` — Metric unit abbreviation (`kilometr` exists, `km` absent).
  4. `R445 např` — Genuine Czech abbreviation (*například*), unresolved because `entries` stores punctuated `např.` (`[adv] abbreviation of například: e.g.`) without a dotless alias.
  5. `R446 nemůže` — Genuine Czech negated verb (*"cannot"*, 3sg present of `nemoci` / negative of `moci`). While `nemoci` (`[verb] negative form of moci`) and `nemůžu` (`1sg`) exist in `entries`, `nemoci` has `0` outgoing verb conjugations in `inflections`, leaving `nemůže` unresolved directly in the DB.
  6. `R493 li` — Genuine Czech conditional/interrogative enclitic (`-li`, stored in `entries` as hyphenated `'-li'`), left unresolved when corpus tokenization stripped the hyphen.
- **Estimates:** `raw_unresolved = 6`, `genuine_missing_estimate = 4` (`usa`, `km`, `např`, `nemůže`), `agglutinative_or_clitic_estimate = 1` (`li` for `-li`).
- **IPA coverage in sample:** `491 / 500` (`98.2%`) entries carry IPA; only `9` lack IPA (`#015 i`, `#202 kč`, `#251 čr`, `#269 m`, `#281 d`, `#331 c`, `#427 p`, `#433 e`, `#492 t`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `68,780` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` inflections pointing to zero-sense entries, `0` self-loop `inflections`, and `0` `table-tags` / `inflection-template` rows.
- **Inflection tag health (`442,574` rows):** `11` `error-unrecognized-form` rows (valid `být` future/conditional rows: `budu`..`budou`, `bych`..`by`), `1` bare `form` row (`caps -> ch`), `1` `canonical` row (`pal! -> pal`), and `4` `error-unknown-tag` diminutive rows (`zimička`, `lípečka`, `raketička`, `buchtička`).
- **POS tag bug (`5` DB-wide):** Beyond `#229 práci`, four non-sample noun case inflections are mis-tagged `[verb]` (`krav`, `nin`, `těžeb`, `těžbě`), and `by` carries a stray semicolon sub-gloss `S1: "; would"`.
- **IPA coverage DB-wide:** Only `915 / 68,780` (`1.33%`) entries lack `ipa` (`98.67%` IPA coverage DB-wide).
- **Full-DB encoding & markup scan (none in top-500 sample):**
  - `entries.etymology:control_or_invisible` (`9` entries): `U+2060` (WORD JOINER) in `šakal`, `peršan`, `bakšiš`, `magický`, `pádišáh`, `persie`, `fársí`, `kalibr`, and `U+00AD` (SOFT HYPHEN) in `plebejec`.
  - `0` `U+FFFD`, `0` non-NFC `entries.word` keys, `0` HTML/wiki markup leaks across `entries` and `senses`.
  - `related_forms`: `2` top-500 rows (`#205 sebe -> oni1`, `#237 vy -> oni1`) carry a trailing Wiktionary footnote digit `1`.
- **Full-DB junk / extraction noise (none in top-500 sample):**
  - `entries.non_target_script` (`204` entries): mainly hyphenated affixes (`-a`, `-ba`), abbreviations (`st.`, `mil.`, `vz.`, `s.`), and multi-word proverbs with punctuation.
  - `entries.punct_or_digit_only` (`3` entries): standalone combining-diacritic entries (`◌́`, `◌̊`, `◌̌`).
  - `senses.boilerplate` (`5` automated hits): `1` cross-reference (`sprovodit: See Usage notes below`) and `4` valid `"see..."` phrases (`zatím ahoj`, `uvidíme se večer`, `zatím`, `viz též`); `0` `senses.stub_lt2` (`<2` chars) rows.

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-cs.txt` and rank `senses` (resolves 14 of 15 sampled defects):**
   - Rank core function words (`conj`, `prep`, `pron`, `verb`, `adv`) ahead of `[character]` letter names (`#001 a`), letter-name nouns (`#222 té`), abbreviations (`#024 po`), and rare noun/adjective/interjection homographs (`#005 je`, `#078 let`, `#083 bez`, `#129 proti`, `#203 letech`, `#220 myslím`, `#224 kolem`, `#254 dál`, `#372 jej`, `#376 něm`).
   - Populating `entries.rank` immediately fixes all `3` winning `inflections` collisions (`je -> být` over `ona`, `letech -> léto` over `let`, `celou -> celý` over `cela`) and prevents base lemmas like `#237 vy` from linking to `vo`.
2. **Fix POS extraction & missing negative verb inflections in `scripts/build-dictionary.ts`:**
   - Correct the Wiktionary noun-case `pos='verb'` mis-tagging on `#229 práci` (plus `krav`, `nin`, `těžeb`, `těžbě`), clean the stray `; would` sub-gloss on `#025 by`, and strip trailing footnote digits (`oni1`) from `related_forms`.
   - Generate or import negated verb forms under `nemoci` (or fallback `ne-` prefix stripping on `moci`) so `R446 nemůže` resolves directly, and add aliases/support for dotless `např` (`např.`), `km`, `usa`, and hyphenless `li` (`-li`).
3. **Strip invisible format characters (`U+2060`, `U+00AD`) from `entries.etymology`:**
   - Clean the `9` affected etymology-tree strings (`šakal`, `peršan`, `bakšiš`, `magický`, `plebejec`, `pádišáh`, `persie`, `fársí`, `kalibr`).
