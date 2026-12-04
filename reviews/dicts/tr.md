# Turkish (`tr`) Dictionary Quality Audit

- **Language:** Turkish (`tr`)
- **Release tag:** `dict-tr-2026-11-13`
- **SHA-256:** `b97d0035a5236e57eae412e2f76f9e554bef7eeb72c3dc0bd567c25c35c1df1b`
- **File size:** 285.39 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `41,505` entries · `61,626` senses · `2,322,472` inflections · `19,396` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-tr.txt` (cutoff rank `R526`; `490` `EXACT` + `10` `INFL`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **42 / 500** | Distinct sampled entries with ≥1 defect (`5` overlap Categories 1 & 2/3) |
| **Sample defect rate** | **8.40%** (`8.4%`) | 95% Wilson CI: **[6.27%, 11.16%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **28 / 500** (`5.60%`) | Letter names, given-name case-folds, circumflex collisions, minor homographs/inflections, non-gloss stub |
| 2. `wrong_pos` | **4 / 500** (`0.80%`) | Title-case `name` (`adam`, `yeter`, `nisan`) + spurious `verb` tag on noun inflection (`başına`) |
| 3. `broken_lemma_or_inflection_link` | **15 / 500** (`3.00%`) | `on->o` (`6`), `ban/san->ben/sen` (`2`), `ben/sen->biz/siz` pronoun-table hijacks (`6`), `halde->hal` (`1`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, placeholder-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero corruptions in keys/IPA/senses (`23` benign `U+2060`/`U+202C` etymology wrappers noted below) |
| **Top-500 raw coverage** | **98.0%** (`490 / 500`) | `470` exact hits, `20` inflection hits (`10` deduplicated), `10` unresolved (`7` agglutinative, `2` missing, `1` leak) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `ve` at `R1` through `#500` `ortak` at `R526`) in `tr-top500.txt`, drawn from `scripts/coverage-corpus-tr.txt` (`4,925` Turkish-lowercased tokens `[a-zçğıöşü]+` from `wordfreq-tr` preserving dotted `i` vs dotless `ı` via `caseFoldLocale: 'tr'`). Skipping `10` unresolved tokens and `16` duplicate resolutions leaves `490` `EXACT` + `10` `INFL` distinct entries.
- **Direct SQLite verification:** Every sampled entry was inspected line-by-line, and all multi-sense entries, suspicious `S0` glosses, `form-of` targets, IPAs, `etymology` codepoints, `related_forms`, and outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were queried read-only against `/tmp/lector-dict-audit/dbs/dictionary-tr.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`3` flagged):** `#210 adı`, `#266 tarihi`, and `#424 işi` are valid multi-row Wiktionary headers (`"inflection of <lemma>:"`) immediately expanded by grammatical sub-definitions at `S1+`, with existing target lemmas (`ad`, `tarih`, `iş`) (`0` colon defects).
  - **`FORM_OF_MISSING_TARGET` (`1` flagged):** `#010 daha` (`S0:[adv] forms the comparative of the following adjective`) is a regex false hit on `"of the following adjective"`, not a `form-of` pointer, and accurately states the primary comparative function of Turkish `daha`.
  - **`LETTER_OR_CHAR_S0` (`11` flagged) & `wordfreq` tokenization artifacts:** Eleven single-letter tokens (`#068 d`, `#076 a`, `#132 i`, `#142 e`, `#217 ı`, `#251 b`, `#259 s`, `#288 m`, `#373 c`, `#413 k`, `#461 t`) reflect `wordfreq-tr` splitting punctuation/apostrophes/initials (`A.Ş.`, `e-posta`, `m²`); none suppresses a standalone Turkish word in `entries`, and all 11 `[character]` definitions are accurate (`0` defects). Likewise, `#359 R372 INFL(den) -> denmek` reflects corpus splitting of ablative suffix `-den` (present in `entries` at `-den`), while standalone `den` is genuinely the 2sg imperative of `denmek` (not flagged as a broken link, though tagged with Wiktionary verb-table person noise).
  - **Valid proper nouns, abbreviations, bound words, & close polysemy excluded:** Genuine top-500 proper names (`#055 türkiye`, `#095 istanbul`, `#235 ankara`, `#241 ali`, `#297 avrupa`, `#329 allah`, `#344 mehmet`, `#365 mustafa`, `#370 ahmet`, `#387 izmir`), standard national abbreviations (`#283 abd`, `#335 tl`), bound component `#403 satın` (`only used in satın almak and its derivatives`, where `satın almak` `[verb] to buy` exists in `entries`), and valid dual-POS/polysemous entries (`#002 bir` `"one"` before `"a, an"`, `#049 önce`, `#074 fazla`, `#107 bugün`, `#116 alan`, `#192 ay`, `#202 geçen`, `#237 gelir` `"income"` / `"comes"`, `#273 yarın`, `#279 sabah`, `#307 film`, `#308 gelecek`, `#310 merkezi`, `#313 yaz`, `#340 yüz`, `#402 resmi`, `#492 etme`) were not penalized.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 28 / 500)

Zero entries have missing senses or empty glosses, and all `3` colon-header entries expand cleanly at `S1+`. However, **28 entries** fail at `sort_order = 0` because `sensesRanked = false` preserves Wiktionary alphabetical POS/etymology ordering and circumflex distinctions, allowing letter names, given-name case-folds, circumflex-dropped homographs, minor noun/inflected senses, and a non-gloss template header to bury or omit the dominant modern Turkish meaning:

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `ve` | `[noun] The name of the Latin script letter V/v.` (`S1 [conj] and`) | `[conj] and` |
| `#011` | 11 | `en` | `[noun] width` (`S1` `cachet`; `S2 [adv] the most ..., the ...-est`) | `[adv] the most ..., the ...-est` |
| `#039` | 39 | `bile` | `[adv] together, with` (dated sense ahead of `S1 [conj] even`) | `[conj] even` |
| `#050` | 50 | `artık` | `[noun] excess, surplus.` (`S1–S3 [adv] after this / any more / now`) | `[adv] anymore, now, from now on` |
| `#058` | 58 | `tarafından` | `[noun] ablative singular 2sg possessive of taraf` (`S1` 3sg; `S2 [postp] by`) | `[postp] by` |
| `#085` | 85 | `biri` | `[noun] accusative singular of bir` (`S2 [pron] someone`, `S3 one of`) | `[pron] someone; one of` |
| `#102` | 102 | `adam` | `[name] a male given name from Arabic...` (`S1` `human`, `S2` `man`) | `[noun] man; human` |
| `#163` | 164 | `hala` | `[noun] paternal aunt (father’s sister)` (`S1 [adv] alternative form of hâlâ`) | `[adv] still, yet` (`hâlâ`) |
| `#216` | 223 | `yoksa` | `[conj] Used other than figuratively or idiomatically: see yok, -sa or ise.` (`S1` `otherwise, or else`) | `[conj] otherwise, or else; or` |
| `#222` | 230 | `al` | `[adj] blood red` (`S1–S6` red/trick; `S7 [verb] 2sg imperative of almak`) | `[verb] 2sg imperative of almak` (`"take!"`) |
| `#269` | 277 | `ana` | `[noun] dative singular of an (“moment”)` (`S1` `mother`, `S2–S4` `main, fundamental`) | `[adj] main, fundamental` / `[noun] mother` |
| `#275` | 283 | `anda` | `[noun] dative singular of ant` (`oath`) (`S1` `locative singular of an` `"moment"`) | `[noun] locative singular of an` (`"at the moment"`) |
| `#282` | 290 | `çıktı` | `[noun] output` (`S2 [verb] 3sg simple past of çıkmak`) | `[verb] 3sg simple past of çıkmak` (`"went/came out"`) |
| `#315` | 325 | `bölüm` | `[noun] verbal noun of bölmek` (`S1` `part`, `S2` `department, section`, `S3` `episode`) | `[noun] part, section, department, episode` |
| `#346` | 358 | `tabi` | `[noun] follower` (`S1` `dependent; subject; servant`; omits `tabii` `"of course"`) | `[adv] of course, naturally` (`tabii`) |
| `#355` | 367 | `başına` | `[verb] 2sg simple present possessive dative of baş` (garbled tag & 2sg before 3sg/`per`) | `[noun] 3sg possessive dative of baş` / `per` |
| `#356` | 368 | `bende` | `[noun] servant, slave` (`S1 [pron] locative of ben`, `S2` `ben + de` `"me too"`) | `[pron] locative of ben` (`"on me / I have"`) |
| `#368` | 381 | `yaş` | `[adj] fresh, wet, moist` (`S1 [noun] age`, `S2 [noun] tear`) | `[noun] age` |
| `#369` | 382 | `ye` | `[noun] The name of the Latin script letter Y/y.` (`S1` Arabic ي; `S2` imp. of `yemek`) | `[verb] 2sg imperative of yemek` (`"eat!"`) |
| `#384` | 397 | `ara` | `[noun] singular dative of ar` (`shame`; `S1–S8` `space/interval`, `S9` imp. of `aramak`) | `[noun] interval, gap, space between` |
| `#410` | 424 | `hatta` | `[noun] locative singular of hat` (`S1` dat. of `hat`; `S2 [adv] moreover, even`) | `[adv] even, moreover, in fact` |
| `#420` | 434 | `yeter` | `[name] a female given name` (`S1` male name; `S2–S4` `yetmek` / `enough`) | `[adj]/[intj] enough` / `3sg aorist of yetmek` |
| `#428` | 442 | `te` | `[noun] The name of the Latin script letter T/t.` (`S1` Arabic ت; `S2 [adv] alternative form of ta`) | `[adv] alternative form of ta` |
| `#430` | 445 | `be` | `[noun] The name of the Latin script letter B/b.` (`S1` Arabic ب; `S2–S3 [intj] hey!`) | `[intj] hey there! / discourse particle` |
| `#451` | 467 | `nisan` | `[name] a male given name` (`S1` female name; `S2 [noun] April`) | `[noun] April` |
| `#455` | 472 | `dahil` | `[noun] involvement` (sole sense `dahl`; omits `dâhil` `"including, included"`) | `[postp]/[adj] including, included` (`dâhil`) |
| `#465` | 485 | `halde` | `[noun] locative singular of hal` (`covered market`; `S1 [adv] despite, although`) | `[adv] despite, although` (or loc. of `hâl`) |
| `#491` | 516 | `şarkı` | `[noun] accusative singular of şark` (`East`; `S1` poss. of `şark`; `S2 [noun] song`) | `[noun] song` |

*(Downstream impact: Because `#384 ara` opens with `singular dative of ar` and `#368 yaş` opens with `fresh, wet, moist`, the `inflections` lemma previews for `#090 arasında`, `#371 arada`, and `#419 yaşında` display `"singular dative of ar"` and `"fresh, wet, moist"` to learners. Likewise, `#269 ana` surfaces Arabic-loan `/aːna/` instead of `/ana/`, `#356 bende` surfaces Persian-loan `/benˈde/` instead of `/ˈben.de/`, and `#163 hala` surfaces `/hɑˈɫɑ/` rather than `/ˈhaː.laː/`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 4 / 500)

Four sampled entries violate the strict POS rubric (`0` NULL/empty/invalid POS rows DB-wide):
- **Title-case proper-name `name` hijacks (`3`):** `#102 adam`, `#420 yeter`, and `#451 nisan` carry `S0.pos = name` ahead of top-500 common Turkish nouns/adjectives (`man`, `enough`, `April`).
- **Direct POS/gloss contradiction (`1`):** `#355 başına` carries `S0.pos = verb` (and `S1.pos = verb`) directly contradicting its nominal morphology gloss `"second-person singular simple present possessive dative of baş"` (`baş` = `[noun] head`). *(DB-wide, only `3` senses exhibit this Wiktionary `verb` + `simple present possessive` artifact: `başına` S0–S1 and `başıma` S0.)*

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#102` | 102 | `adam` | `[name]` (`a male given name from Arabic, less common variant of Adem`) | `noun` |
| `#355` | 367 | `başına` | `[verb]` (`second-person singular simple present possessive dative of baş`) | `noun` / `postp` |
| `#420` | 434 | `yeter` | `[name]` (`a female given name`) | `adj` / `intj` / `verb` |
| `#451` | 467 | `nisan` | `[name]` (`a male given name`) | `noun` |

*(Entries tagged `noun` for `"The name of the Latin script letter ..."` [`ve`, `ye`, `te`, `be`] or nominalized case-inflected participles [`#063 olduğunu`] match their `S0.gloss` text and are excluded from `wrong_pos` per calibration rules.)*

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 15 / 500)

There are `0` orphaned inflections, `0` inflections pointing to zero-sense lemmas, and `0` self-loops. However, **15 inflected surface entries** resolve via winning `inflections` row (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`) to a wrong or unrelated lemma:
- **`on` (`ten`) capturing 3rd-person pronoun `o` (`he, she, it`) (`6`):** Because `entries.rank` is `NULL` and `on` (`R343`) has lower `rowid`s (`212–234`) than `o` (`R16`), all six oblique/plural forms (`onu`, `onun`, `ona`, `onlar`, `onların`, `onları`) map first to `[num] ten` instead of `[pron] he, she, it`.
- **Rare homographs capturing 1sg/2sg datives `bana`/`sana` (`2`):** `ban` (`[noun] ban`, absent from top 4,925) beats `ben` on `#057 bana`, and `san` (`[noun] name`, `R987`) beats `sen` (`R27`) on `#073 sana`.
- **Shared pronoun-table leakage (`ben->biz` & `sen->siz`) (`6`):** Wiktionary's declension tables on `ben` (`I`) and `sen` (`you sg`) emit plural rows for `bizim`, `bize`, `bizi`, `size`, `sizin`, and `sizi` whose lower `rowid`s beat `biz` (`we`) and `siz` (`you pl/formal`).
- **Circumflex-dropped collision (`1`):** `#465 halde` (`despite, although`) links exclusively (`rowid=24388`) and in `S0` to `hal` (`[noun] covered market`, from French *halle*) instead of `hâl` (`[noun] state, position, situation`).

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#057` | 57 | `bana` | `ban (dative,singular)` (`[noun] ban`, `rowid=4189`) ahead of `ben` | `ben` (`[pron] I, me`) |
| `#073` | 73 | `sana` | `san (dative,singular)` (`[noun] name`, `rowid=6690`) ahead of `sen` | `sen` (`[pron] you`) |
| `#106` | 106 | `bizim` | `ben (genitive,plural)` (`[pron] I, me`, `rowid=4460`) ahead of `biz` | `biz` (`[pron] we`) |
| `#114` | 114 | `size` | `sen (dative,plural)` (`[pron] you sg`, `rowid=21438`) ahead of `siz` | `siz` (`[pron] you pl/formal`) |
| `#123` | 123 | `onu` | `on (accusative,definite,singular)` (`[num] ten`, `rowid=214`) ahead of `o` | `o` (`[pron] he, she, it`) |
| `#139` | 139 | `bize` | `ben (dative,plural)` (`[pron] I, me`, `rowid=4450`) ahead of `biz` | `biz` (`[pron] we`) |
| `#152` | 153 | `sizin` | `sen (genitive,plural)` (`[pron] you sg`, `rowid=21447`) ahead of `siz` | `siz` (`[pron] you pl/formal`) |
| `#167` | 168 | `onun` | `on (genitive,singular)` (`[num] ten`, `rowid=231`) ahead of `o` | `o` (`[pron] he, she, it`) |
| `#174` | 175 | `bizi` | `ben (accusative,definite,plural)` (`[pron] I, me`, `rowid=4448`) ahead of `biz` | `biz` (`[pron] we`) |
| `#189` | 191 | `sizi` | `sen (accusative,definite,plural)` (`[pron] you sg`, `rowid=21436`) ahead of `siz` | `siz` (`[pron] you pl/formal`) |
| `#199` | 202 | `ona` | `on (dative,singular)` (`[num] ten`, `rowid=218`) ahead of `o` | `o` (`[pron] he, she, it`) |
| `#258` | 266 | `onlar` | `on (nominative,plural)` (`[num] ten`, `rowid=212`) ahead of `o` | `o` (`[pron] he, she, it`) |
| `#465` | 485 | `halde` | `hal (locative,singular)` (`[noun] covered market`, `rowid=24388`) — sole row | `hâl` (`[noun] state, situation`) |
| `#469` | 490 | `onların` | `on (genitive,plural)` (`[num] ten`, `rowid=233`) ahead of `o` | `o` (`[pron] he, she, it`) |
| `#485` | 510 | `onları` | `on (accusative,definite,plural)` (`[num] ten`, `rowid=216`) ahead of `o` | `o` (`[pron] he, she, it`) |

*(Non-blocking base-lemma noise: Base headwords matched via `EXACT` also carry spurious incoming `inflections` rows masked by exact lookup—most notably `#339 yemek -> götü yemek [alternative: "To have the balls."]`, `#004 için -> içmek`, `#008 ile -> il`, `#020 ama -> am`, `#029 yeni -> yen`, `#037 ise -> is`, `#048 yer -> yemek`, `#056 aynı -> ayn`, `#062 biz -> ben`, `#071 devam -> deva`, `#103 siz -> sen`, `#117 bazı -> baz`, `#122 kadın -> kadı`, `#159 eğer -> eğmek`, `#204 süre -> sürmek`, `#242 asla -> asıl`, `#248 karar -> kararmak`, `#262 yakın -> yakmak`, `#338 yardım -> yarmak`, `#384 ara -> ar`, `#403 satın -> satmak`, `#410 hatta -> hat`, `#436 sayın -> sayı`, `#437 takım -> tak`, `#467 kesin -> kesmek`, `#491 şarkı -> şark`—and `#169 su S11` `"clipping of sutaş"` references missing minor noun `sutaş`. Note also `#423 hepsi` `"all, all of it"` triggered a false `FORM_OF` regex match on `"of it"` in `tr-top500.txt` only.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a valid Turkish headword, inflection, proper name, national abbreviation, or corpus-split Turkish alphabet letter with valid English definitions and clean IPA where present.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` for real encoding corruptions across the 500 sampled entries. Direct SQLite/hex inspection confirms **zero `U+FFFD` replacement characters**, zero mojibake, zero HTML/wiki markup, and 100% NFC UTF-8 keys across `entries.word`, `entries.ipa`, `senses`, `inflections`, and `related_forms`. In particular, `#296 akşam` (`from Sogdian 𐫟𐫢𐫀𐫖`) contains valid astral Sogdian UTF-8 (`U+10ADF`–`U+10AE2`), not `U+FFFD`.

*(Per cross-language calibration, **23 sampled entries** carrying benign Wiktionary `U+2060` `WORD JOINER` slash-wrappers or `U+202C` bidi PDF marks solely inside **`entries.etymology`** are tracked under Full-DB Structural & Encoding Health rather than counted as entry defects: `U+2060` only on `#002 bir`, `#003 bu`, `#009 ne`, `#018 ben`, `#019 var`, `#042 benim`, `#059 türk`, `#062 biz`, `#109 az`, `#128 kişi`, `#172 bin`, `#284 beraber`, `#296 akşam`, `#304 beri`, `#332 on`, `#357 beş`, `#384 ara`, `#385 at`, `#395 altı`, `#454 ağır`; `U+202C` only on `#029 yeni`, `#360 dün`; and both on `#050 artık`, plus minor unspaced `{{etymon}}` tree concatenation such as `Arabic وَ (wa)der.` on `#001 ve` and `Old Persian ...der.` on `#356 bende`.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-tr.txt` (`4,925` lowercase `[a-zçğıöşü]+` tokens from `wordfreq-tr`).
- **Raw top-500 coverage:** **98.0%** (`490 / 500` resolved: `470` `EXACT` + `20` `INFL` hits across `R1..R500`; `10` duplicate `INFL` resolutions deduplicated out of the 500-entry distinct sample).
- **Unresolved tokens (`10`):**
  - **Agglutinative / clitic forms (`7`):** `R143 vardır` (`var` + `-dır`), `R204 kendini` (`kendi` + `-n-i`), `R205 olabilir` (`ol-` + `-abil-ir`), `R207 ardından` (`ardı`/`art` + `-n-dan`), `R220 olması` (`ol-` + `-ma-sı`), `R356 nedeniyle` (`neden` + `-i-yle`), `R450 kendimi` (`kendi` + `-m-i`). At runtime in `ReaderApp/api/src/lib/lookup/lang/tr.ts`, `turkishStemCandidates` recovers `6` of these `7`, leaving only potential-mood `olabilir` (`-abil-`) unrecovered.
  - **Genuine missing entries (`2`):** `R315 dr` (dotless form of `dr.`, which exists in `entries` as `[noun] abbreviation of doktor`) and `R479 tv` (missing completely, though `televizyon` exists).
  - **Corpus foreign leak (`1`):** `R406 the` (English definite article in `wordfreq-tr`).
- **Estimates:** `raw_unresolved = 10`, `genuine_missing_estimate = 2`, `agglutinative_or_clitic_estimate = 7`.
- **Sample IPA sparsity:** `134 / 500` (`26.80%`) sampled entries lack `ipa` (predominantly inflected forms, plus uninflected `mi`, `ise`, `karşı`, `kimse`, `yanlış`, `tabi`, `dolu`, `belediye`, `güvenlik`, `nisan`, `yönetim`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking flags:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `41,505` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` `inflections` pointing to zero-sense entries, `0` self-loop `inflections`, and `0` `table-tags`/`inflection-template` rows.
- **Inflection tag anomalies (`2,322,472` rows):**
  - **`85,432` `error_unrecognized_form`/`form` rows:** `85,431` `error-unrecognized-form` rows (e.g., `#013 olarak -> olmak`, `#203 olup -> olmak`, `#216 yoksa -> yok`, `#290 oldukça -> olmak`) + `1` bare `form` row (`caps -> i`), plus `2` `error-unknown-tag` rows (`nev'i -> nev`, `mehterân -> mehter`) and `118` `canonical` rows (`bravo!`, `hāle`, `dīne`).
  - **Systematic Wiktionary Turkish verb-table person/number drift:** `22,658` rows tagged `past,plural,second-person` (`oldu`, `geldi`, `dedi`), `22,656` tagged `continuative,plural,second-person` (`ediyor`, `geliyor`, `istiyor`), and `5,664` tagged `first-person,imperative,plural` (`al`, `gel`, `ol`, `ye`, `et`, `den`) reflect Wiktionary Turkish conjugation-table template quirks, though the linked target lemmas themselves are correct.
- **DB-wide IPA sparsity:** `24,974 / 41,505` (`60.17%`) entries lack `ipa`.
- **Full-DB encoding scan:**
  - `entries.etymology:control_or_invisible`: `238` rows (`232` with `U+2060`, `4` with `U+202C`, `3` with `U+2069`, `1` with `U+2067`).
  - `0` `U+FFFD`, `0` mojibake, `0` HTML/wiki markup in `entries`, `senses`, or `inflections`.
- **Full-DB junk / extraction scan:**
  - `entries.punct_or_digit_only` (`19` rows: `×`, `@`, `%`, `101`, `0.`–`5.`); `entries.non_target_script` (`78` rows: abbreviations `vs.`, `dr.`, `av.`, `vb.`, `a.b.d.`, ordinals `1'inci`–`3'üncü`, `washington, d.c.`, combining cedilla `◌̧`).
  - `senses.boilerplate` (`3` English false hits: `görüşürüz: see you`, `seneye görüşürüz: see you next year`, `görüşmek üzere: see you later`); `senses.stub_lt2` (`0`); `related_forms` placeholder (`1`: `müstehcenlik -> "—"`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-tr.txt` and rank `senses` (resolves 28 Category 1, 4 Category 2, and 9 of 15 Category 3 defects):**
   - Rank top-5,000 Turkish words in `entries.rank` so `selectInflectionLemma` prefers `o` over `on` (`onu`, `onun`, `ona`, `onlar`, `onların`, `onları`), `ben` over `ban` (`bana`), `sen` over `san` (`sana`), and `hâl` over `hal` (`halde`).
   - Reorder merged `senses` to demote letter names (`ve`, `ye`, `te`, `be`), title-case given names (`adam`, `yeter`, `nisan`), bare morphological/boilerplate pointers (`biri`, `tarafından`, `bölüm`, `yoksa`), and archaic/minor homographs (`en`, `bile`, `artık`, `al`, `ana`, `anda`, `çıktı`, `bende`, `yaş`, `ara`, `hatta`, `şarkı`).
2. **Bridge circumflex-dropped / colloquial Turkish spellings and fix `{{tr-noun}}`/`pronoun` extraction:**
   - Emit `alternative` links and secondary senses (with higher frequency weighting for modern un-circumflexed forms) from `hâlâ -> hala`, `hâl -> hal` (and re-target `halde -> hâl`), `dâhil -> dahil`, `tabii -> tabi`, `resmî -> resmi`, and `merkezî -> merkezi`; add `dr -> dr.` and `tv` (`television`).
   - Prevent `ben` and `sen` declension tables from emitting `biz*` and `siz*` plural inflections ahead of `biz` and `siz` (`bizim`, `bize`, `bizi`, `size`, `sizin`, `sizi`), fix the `pos='verb'` / `simple present possessive` template bug on `başına`/`başıma`, filter phrase leaks like `yemek -> götü yemek`, and extend `turkishStemCandidates` in `ReaderApp` for `-abil-` (`olabilir`).
3. **Strip invisible format/bidi controls in `scripts/build-dictionary.ts`:**
   - Strip `\p{Cf}` invisible/bidi control characters (`U+2060`, `U+202C`, `U+2067`, `U+2069`) from `entries.etymology` (`238` rows DB-wide, `23` in top 500) and normalize unspaced `{{etymon}}` `der.`/`bor.` boundaries.
