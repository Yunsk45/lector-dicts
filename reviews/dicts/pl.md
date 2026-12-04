# Polish (`pl`) Dictionary Quality Audit

- **Language:** Polish (`pl`)
- **Release tag:** `dict-pl-2026-11-13`
- **SHA-256:** `6a35594c0b06e2bc33c0862ee0c5b1bc3df7cbdc89d739db3f39658c55704b50`
- **File size:** `168.24 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Polish.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `173,464` entries · `275,486` senses · `1,150,172` inflections · `78,958` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-pl.txt` (cutoff rank `R505`; `492` `EXACT` hits + `3` `INFL` hits, skipping `5` unresolved tokens)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **37 / 500** | Distinct sampled entries with `>= 1` defect (`9` span two categories) |
| **Sample defect rate** | **7.40%** (`7.4%`) | 95% Wilson CI: **[5.42%, 10.03%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **26 / 500** (`5.20%`) | Letter-name hijacks (`w`, `i`, `z`, `o`, `a`, `u`), `pan`, `Template:syn of`, missing `ok`/`prostu`, rare homographs |
| 2. `wrong_pos` | **7 / 500** (`1.40%`) | Non-lexical `character` (`w`, `i`, `z`, `o`, `a`, `u`) and `name` (`pan`) on top-250 Polish words |
| 3. `broken_lemma_or_inflection_link` | **12 / 500** (`2.40%`) | Unranked `rowid` inflection hijacks (`11`) + bogus tag-extraction artifact `INFL(in) -> cłapok` |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, or placeholder-only entries in sample |
| 5. `encoding_problem` | **2 / 500** (`0.40%`) | Unexpanded `Template:syn of` in `#182 stanie` (`S0`) + raw `[[butter]` markup in `#299 prawda` (`S8`) |
| **Top-500 raw coverage** | **99.0%** (`495 / 500`) | `492` exact hits, `3` inflection hits (`różnych`, `ramach`, plus bogus `in`), `5` unresolved |

---

## Methodology & Sampling Notes

- **Sampling:** Inspected all `500` lines (`#001` `w` at `R1` through `#500` `grupa` at `R505`) in `/tmp/lector-dict-audit/bundles/pl-top500.txt`, drawn from `scripts/coverage-corpus-pl.txt` (`4,982` tokens from `wordfreq-pl`, Polish alphabet + hyphen), skipping the `5` unresolved tokens (`R192 the`, `R249 np`, `R333 of`, `R479 ii`, `R487 x`). `492` entries resolved via `EXACT` match and `3` via `INFL` (`#422 R425 INFL(różnych) -> różny`, `#426 R429 INFL(in) -> cłapok`, `#465 R468 INFL(ramach) -> rama`).
- **Direct SQLite verification:** Every entry `#001`–`#500` was read line-by-line, and all multi-POS entries, `form-of` targets, outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid`, `ipa`, `etymology`, and `related_forms` were verified read-only against `/tmp/lector-dict-audit/dbs/dictionary-pl.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`58` flagged):** Every one of the `58` flagged entries (e.g., `#024 tego`, `#050 które`, `#091 tych`, `#128 innych`, `#187 rzeczy`, `#262 jednym`, `#331 państwa`, `#484 żadnych`) uses a valid multi-row Wiktionary `"inflection of <lemma>:"` header followed immediately by `S1+` grammatical sub-tags under the same POS, with existing target lemmas (`0` colon defects; `#474 działa` is defective for `działo` beating `działać`, not for its colon header).
  - **`LETTER_OR_CHAR_S0` (`15` flagged):** Six single-letter keys (`#001 w`, `#002 i`, `#007 z`, `#011 o`, `#013 a`, `#090 u`) are core top-100 Polish prepositions and conjunctions whose `S0` (and for `i`, entire entry) is hijacked by `[character]` alphabet definitions; all `6` are flagged under both Category 1 and Category 2. The remaining `9` (`#099 r`, `#238 d`, `#268 s`, `#295 c`, `#322 m`, `#404 p`, `#418 e`, `#448 b`, `#495 t`) enter `wordfreq-pl` via period-stripped abbreviations (`r.`, `s.`, `p.`, `t.`, `b.`, `c.`, `m.`, `d.`) or hyphenations/enumerations (`e-mail`) rather than standalone Polish words and were **not** penalized.
  - **`PROPER_NOUN_S0` (`3` flagged):** `#167 polsce` (`dative/locative singular of Polska`) and `#243 polska` (`Poland`, with `S1` fem. sg. of `polski`) are genuine top-250 Polish proper names (`Polska`) and were **not** penalized; `#234 pan` (`Pan (Greek god of nature)`) hijacks core Polish noun/pronoun `pan` and is flagged under Categories 1 and 2.
  - **`ABBREV_S0` (`5` flagged) & `FORM_OF_MISSING_TARGET` (`1` flagged):** `#381 usa` (`targetKey="the"` regex false positive inside `"the United States of America"`), `#408 nr` (`abbreviation of numer`), `#483 zł` (`abbreviation of złoty`), `#480 sa` (`initialism of spółka akcyjna`, corresponding to `S.A.`), and `#104 sie` (`abbreviation of sierpień`, entering the corpus via diacritic-stripped `się` typo noise) are all legitimate Wiktionary abbreviations/initialisms for their exact spellings and were **not** penalized. Similarly, `#406 de` (`ass, arse, butt`) and `#447 and` (`starost's manor house`) represent genuine (albeit rare/colloquial) Polish headwords matching foreign/corpus leaks and are not junk.
  - **Unflagged high-frequency polysemy & semicolon `form-of` targets:** Dual-POS entries whose `S0` is a standard, everyday modern Polish word—`#006 to` (`[conj] be` vs `[pron] this/it`), `#017 za` (`too` vs `behind/for`), `#021 tym` (`the [more]` vs `ten/to`), `#032 może` (`maybe` vs `can`), `#103 masz` (`here you are!` vs `you have`), `#123 im` (`the [more]` vs `to them`), `#142 były` / `#309 byli` (`former` vs `were`), `#173 nim` (`before` vs `him/it`), `#224 proszę` (`please!` vs `I ask`), `#228 prawa` (`right` vs `law`), `#245 dziękuję` (`thank you` vs `I thank`), `#290 dobra` (`alright` vs `good`), `#337 dość` (`enough!` vs `quite`), `#363 danych` (`given` vs `data`), `#372 znaczy` (`that is` vs `means`), `#379 pomocy` (`help!` vs `help`), `#414 dzieje` (`history` vs `happens`), `#428 myśli` (`thought` vs `thinks`), `#449 gra` (`play/game` vs `plays`)—were excluded per the polysemy rubric. Note also that `#009 jest` (`... of być; is`) and `#388 mniej` (`... of mało; less`) trigger `ReaderApp`'s semicolon `parseFormOfGloss()` bug at runtime, but fall back cleanly to `być` and `mało` via `inflections` (`0` DB-level target failures).

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 26 / 500)

Zero entries have `0` senses or empty glosses, and all `58` colon headers expand properly at `S1+`. However, **26 entries** fail at `sort_order = 0`: one core word (`#002 i`) completely lacks its conjunction/particle senses; one (`#166 ok`) omits the international loanword `"OK"`; one (`#182 stanie`) opens with an unrendered `Template:syn of` leak; one (`#150 prostu`) provides only an archaic grammatical pointer; six (`w`, `i`, `z`, `o`, `a`, `u`) lead with alphabet letter definitions; one (`#234 pan`) leads with Greek mythology; and `16` place archaic, obsolete, dialectal, or rare technical homographs ahead of the primary modern meaning.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `w` | `[character] The twenty-eighth letter of the Polish alphabet...` (`S1–S9 [prep]`) | `[prep]` `in, at, on` |
| `#002` | 2 | `i` | `[character] The twelfth letter of the Polish alphabet...` (`conj`/`particle` omitted) | `[conj]` `and` / `[particle]` `also, even` |
| `#007` | 7 | `z` | `[character] The thirtieth letter of the Polish alphabet...` (`S1–S6, S8–S9 [prep]`) | `[prep]` `with; from; out of` |
| `#011` | 11 | `o` | `[character] The twentieth letter of the Polish alphabet...` (`S1–S6 [prep]`) | `[prep]` `about (concerning); at` |
| `#013` | 13 | `a` | `[character] The first letter of the Polish alphabet...` (`S5–S11 [conj]`) | `[conj]` `and, but, whereas` |
| `#036` | 36 | `oraz` | `[adv] at the same time` (Old Polish temporal adverb; `S1 [conj]`) | `[conj]` `and, as well as` |
| `#071` | 71 | `bez` | `[noun] elder (bush of genus Sambucus)` (`S1` `lilac`; `S2–S13 [prep]`) | `[prep]` `without, lacking` |
| `#089` | 89 | `była` | `[noun] female equivalent of eks (“ex”) (ex-partner)` (`S2` `być`) | `[verb]` 3sg feminine past of `być` (`was`) |
| `#090` | 90 | `u` | `[character] The twenty-seventh letter of the Polish alphabet...` (`S2–S8 [prep]`) | `[prep]` `by, at, near, chez` |
| `#119` | 119 | `mu` | `[intj] moo (sound made by cows and bulls)` (`S1–S2 [pron]`) | `[pron]` dative singular mute of `on` (`him, to him`) |
| `#127` | 127 | `dnia` | `[adv] during a day; daily` (`S1 [noun]`) | `[noun]` genitive singular of `dzień` (`day`) |
| `#129` | 129 | `je` | `[intj] denotes impatience, disapproval ey!` (`S1–S2 [pron]`, `S3 [verb]`) | `[pron]` acc. of `one`/`ono` (`them/it`) or `jeść` (`eats`) |
| `#150` | 150 | `prostu` | `[noun] old dative of prosty` (sole sense; `prosty` = `straight`) | `[adv]` `simply, just` (in `po prostu`) |
| `#162` | 162 | `miał` | `[noun] powder; dust (finely ground or pulverized substance)` (`S1 [verb]`) | `[verb]` 3sg masculine past of `mieć` (`had`) |
| `#166` | 166 | `ok` | `[noun] genitive plural of oko (some meanings)` (sole sense) | `[intj]`/`[adv]`/`[adj]` `OK, okay, all right` |
| `#182` | 182 | `stanie` | `[noun] Template:syn of` (`S1` verbal noun, `S2` `stan`, `S3–S4` `stanąć`/`stać`) | `[noun]` loc./voc. sg. of `stan` or 3sg future of `stać`/`stanąć` |
| `#185` | 185 | `moja` | `[noun] female equivalent of mój; synonym of żona (“wife”)` (`S1 [pron]`) | `[pron]` feminine nom./voc. sg. of `mój` (`my`) |
| `#214` | 215 | `musi` | `[particle] synonym of chyba /prawdopodobnie (“probably”)` (`S1 [verb]`) | `[verb]` 3sg present of `musieć` (`must, has to`) |
| `#234` | 235 | `pan` | `[name] Pan (Greek god of nature)` (`S2/S6/S12 [noun]`, `S17 [pron]`) | `[noun]` `gentleman, Mr, sir` / `[pron]` `you` (polite) |
| `#316` | 318 | `wiesz` | `[adj] synonym of wszystek` (obsolete/dialectal; `S1 [verb]`) | `[verb]` 2sg present indicative of `wiedzieć` (`you know`) |
| `#328` | 330 | `zbyt` | `[noun] sale (act of selling)` (`S1` `demand, market`; `S2–S3 [particle]`) | `[particle]` `too` (more than enough) |
| `#346` | 349 | `da` | `[intj] used to express joy` (`S1 [verb]`) | `[verb]` 3sg future indicative of `dać` (`will give`) |
| `#355` | 358 | `dobre` | `[noun] good, goodness (...)` (`S1` `good`; `S2–S4 [adj]`) | `[adj]` inflection of `dobry:` (`good`) |
| `#441` | 444 | `rady` | `[adj] obsolete form of rad` (`S1` `rad`; `S2–S4 [noun]`) | `[noun]` inflection of `rada:` (`advice; council`) |
| `#464` | 467 | `podoba` | `[noun] pattern, template` (`S1–S3` archaic nouns; `S4 [verb]`) | `[verb]` 3sg present of `podobać` (`appeals / likes`) |
| `#474` | 477 | `działa` | `[noun] inflection of działo:` (`cannon/gun`; `S4 [verb]`) | `[verb]` 3sg present indicative of `działać` (`works, acts`) |

*(Downstream impact: Because `#001 w`, `#007 z`, and `#234 pan` are hijacked at `S0`, form-of lookup chains for `#146 we -> w`, `#031 ze -> z`, and `#265 pani -> pan` also inherit the hijacking letter/mythology sense unless patched at runtime. Likewise, `#001 w` and `#007 z` ship letter-name IPAs `/ˈvu/` and `/ˈzɛt/` instead of `/v/` and `/z/`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 7 / 500)

Seven top-250 Polish words carry a non-lexical `S0.pos` (`character` or `name`) due to alphabet-letter or proper-noun hijacks. Zero entries in the sample (or full DB) have `NULL`, empty, or invalid POS tags, and zero entries have a POS tag directly contradicting `S0.gloss`.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#001` | 1 | `w` | `[character]` (`The twenty-eighth letter of the Polish alphabet...`) | `prep` |
| `#002` | 2 | `i` | `[character]` (`The twelfth letter of the Polish alphabet...`) | `conj` / `particle` |
| `#007` | 7 | `z` | `[character]` (`The thirtieth letter of the Polish alphabet...`) | `prep` |
| `#011` | 11 | `o` | `[character]` (`The twentieth letter of the Polish alphabet...`) | `prep` |
| `#013` | 13 | `a` | `[character]` (`The first letter of the Polish alphabet...`) | `conj` |
| `#090` | 90 | `u` | `[character]` (`The twenty-seventh letter of the Polish alphabet...`) | `prep` |
| `#234` | 235 | `pan` | `[name]` (`Pan (Greek god of nature)`) | `noun` / `pron` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 12 / 500)

There are `0` orphaned `inflections` rows, `0` inflections pointing to zero-sense entries, and `0` broken `form-of` targets on valid inflections in the top 500. However, **12 entries** resolve to a wrong or spurious winning `inflections` lemma under `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`: `11` due to unranked `rowid` tie-breaks (`entries.rank` is `NULL` across all `173,464` entries), and `1` (`#426 INFL(in) -> cłapok`) due to a bogus template gender-tag extraction (`type='masculine'`).

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#026` | 26 | `ma` | `rowid=29422 -> moja (alternative)` (`[noun] ... synonym of żona (“wife”)`) ahead of `mieć` (`rowid=29423`) | `mieć` (`[verb] to have`) |
| `#029` | 29 | `mi` | `rowid=1145 -> my (alternative)` (`[pron] we; first person plural`) ahead of `ja` (`rowid=1146`) | `ja` (`[pron] I`) |
| `#030` | 30 | `mnie` | `rowid=632 -> mi (alternative)` (`[pron] dative singular mute of ja`) ahead of `ja` (`rowid=633`) | `ja` (`[pron] I`) |
| `#044` | 44 | `mam` | `rowid=2459 -> mama (genitive,plural)` (`[noun] mum, mom, mother`, `R694`) ahead of `mieć` (`rowid=2460`, `R171`) | `mieć` (`[verb] to have`) |
| `#080` | 80 | `ludzie` | `rowid=25307 -> lud (locative,singular)` (`[noun] people, folk`, `R>5000`) ahead of `człowiek` (`rowid=25308`, `R389`) | `człowiek` (`[noun] man, human, person`) |
| `#124` | 124 | `mamy` | `rowid=2457 -> mama (nominative,plural)` (`[noun] mum, mom, mother`, `R694`) ahead of `mieć` (`rowid=2458`, `R171`) | `mieć` (`[verb] to have`) |
| `#193` | 194 | `lepiej` | `rowid=23050 -> dobro (comparative)` (`[noun] good, goodness`, `R4129`) ahead of `dobrze` (`rowid=23051`, `R97`) | `dobrze` (`[adv] well`) |
| `#306` | 308 | `razy` | `rowid=15427 -> raza (nominative,plural)` (`[noun] alternative form of raz`, `R>5000`) ahead of `raz` (`rowid=15428`, `R118`) | `raz` (`[noun] time, instance`) |
| `#359` | 362 | `razie` | `rowid=15435 -> raza (locative,singular)` (`[noun] alternative form of raz`, `R>5000`) ahead of `raz` (`rowid=15436`, `R118`) | `raz` (`[noun] time, instance`) |
| `#426` | 429 | `cłapok` (`INFL(in)`) | `rowid=1129208: in -> cłapok (masculine)` (`footrest in a weaving workshop`; `rowid=1129209 -> dziylec`) | Remove bogus `in -> cłapok` / `dziylec` rows |
| `#441` | 444 | `rady` | `rowid=6152 -> rad (nominative,plural)` (`[adj] glad`, `R>5000`) ahead of `rada` (`rowid=6153`, `R1749`) | `rada` (`[noun] advice; council`) |
| `#474` | 477 | `działa` | `rowid=74714 -> działo (nominative,plural)` (`[noun] gun/cannon`, `R2400`) ahead of `działać` (`rowid=74715`, `R1870`) | `działać` (`[verb] to act, work`) |

*(Note: Non-inflected base lemmas resolved via `EXACT` match also carry noisy incoming `inflections` rows masked at lookup—e.g., `#003 nie -> one`, `#008 do -> dość`, `#014 ale -> ala`, `#018 od -> ode`, `#034 ja -> jo`, `#047 też -> tenże`, `#065 tam -> tama`, `#074 lub -> lubić`, `#086 także -> tak że`, `#088 on -> ona`, `#096 niż -> nizać`, `#111 dzięki -> dzięka`, `#125 życie -> żyć`, `#145 sposób -> sposobić`, `#171 mieć -> miewać`, `#234 pan -> pani`, `#248 prawo -> prawy`, `#258 prawie -> prawo`, `#337 dość -> dojść`, `#340 robić -> zrobić`, `#380 powinien -> powinna`, `#396 rzecz -> rzec`—while `#043 ich`, `#117 nich`, and `#429 nimi` rank nonvirile `one` (`error-unrecognized-form`) ahead of virile `oni`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled headword is a valid Polish word, proper name, standard abbreviation, or `wordfreq` single-letter artifact (`#182 stanie` retains valid senses `S1–S4` alongside its unrendered `Template:syn of` `S0` counted under Category 1, and `#426 INFL(in) -> cłapok` resolves to a valid Silesian dialect noun via a bogus `inflections` row counted under Category 3).

---

### 5. Encoding Problems (`encoding_problem`: 2 / 500)

Two sampled entries contain raw, unstripped Wiktionary template or wiki link markup inside `senses.gloss`: `#182 stanie` (`S0`: literal unexpanded `Template:syn of`) and `#299 prawda` (`S8`: unclosed `[[butter]`). All `500` sampled `entries.word` keys are NFC UTF-8, and zero sampled rows contain `U+FFFD`, mojibake, HTML tags/entities, or stray control/invisible characters.

| #Index | Corpus Rank | Word | Field | Defect Detail |
| --- | ---: | --- | --- | --- |
| `#182` | 182 | `stanie` | `senses.gloss` (`S0`) | Unexpanded Wiktionary template name `Template:syn of` |
| `#299` | 301 | `prawda` | `senses.gloss` (`S8`) | Unstripped wiki markup in `concave part of a [[butter] churn` |

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-pl.txt` (`4,982` lowercase Polish-alphabet tokens from `wordfreq-pl`).
- **Raw top-500 coverage:** **99.0%** (`495 / 500`: `492` `EXACT` hits + `3` `INFL` hits, though `R429 in` only matched via the bogus `in -> cłapok` row, yielding `98.8%` genuine coverage).
- **Unresolved tokens (`5`):**
  1. `R192 the` — English definite article leak in `wordfreq-pl`.
  2. `R249 np` — Genuine Polish abbreviation (*na przykład*, "for example"), unresolved only because `entries` stores punctuated `np.` (`[particle] abbreviation of na przykład; e.g., for example.`).
  3. `R333 of` — English preposition leak in `wordfreq-pl`.
  4. `R479 ii` — Roman numeral (`II`, e.g. *II wojna światowa*, *Jan Paweł II*).
  5. `R487 x` — Non-Polish-alphabet letter / Roman numeral / symbol (`x`).
- **Estimates:** `raw_unresolved = 5`, `genuine_missing_estimate = 1` (`np` dotless abbreviation alias), `agglutinative_or_clitic_estimate = 0`.
- **Sample IPA completeness:** Exceptional IPA coverage — `499 / 500` (`99.8%`) sampled entries have `ipa`, with only `#104 sie` (`None`) lacking IPA. However, `#001 w` (`/ˈvu/`), `#007 z` (`/ˈzɛt/`), and `#166 ok` (`/ˈɔk/`) ship the pronunciation of the hijacking letter/homograph rather than `/v/`, `/z/`, and `/ˈɔ.kɛj/`.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `173,464` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` inflections to zero-sense entries, and `0` self-loop `inflections`.
- **IPA completeness DB-wide:** Only `251 / 173,464` (`0.14%`) entries across the entire database have `NULL`/empty `ipa` (`baby`, `sie`, `adjacent`, `gru`, `sty`, `'`, `tel.`, `pp.`, etc.).
- **Inflection tag health (`1,150,172` rows):**
  - `0` `table-tags` or `inflection-template` metadata rows.
  - `78,553` `error-unrecognized-form` rows (`78,555` reported by stats extractor; `78,564` total `error-*` rows including `11` `error-unknown-tag` rows), predominantly combined Polish adjective/pronoun paradigm cells (`neuter,singular`, `genitive,plural`, `dative,plural`, `feminine,singular`, `plural,virile`), `2` bare `form` rows, and `38` `canonical` rows (`29` bare `canonical`).
  - Spurious gender-tag extraction artifacts such as `rowid=1129208–1129209` (`in -> cłapok`, `in -> dziylec` with `type='masculine'`).
- **Full-DB encoding & markup scan:**
  - `0` non-NFC `entries.word` keys, `0` `U+FFFD`, `0` `senses.stub_lt2` rows.
  - `entries.etymology:control_or_invisible`: `77` rows (`U+2060` WORD JOINER, `U+202C` POP DIRECTIONAL FORMATTING, `U+00AD` SOFT HYPHEN — `0` in sample). *(In addition, `27,180` `{{etymon}}` etymology trees contain collapsed `der.\n` / `bor.\n` separator tokens.)*
  - `entries.etymology:wiki_markup`: `1` row (`memfis`, outside sample).
  - `senses.gloss:wiki_markup`: `10` rows (`#299 prawda` S8 `[[butter]` in sample; plus `wata`, `ramię`, `próg`, `bacówka`, `powstać` `{{syn of|...`, `nabałamucić`, `bącek`, `chrónić`, `chrustać`), plus `1` unexpanded template header (`#182 stanie` S0 `Template:syn of`).
  - `senses.gloss:control_or_invisible`: `3` rows (`U+00AD` soft hyphen in `drugo-tylo`, `przywilejka`, `matuśka` — `0` in sample).
  - `inflections.form:control_or_invisible`: `3` rows (`U+00AD` soft hyphen in `ko­lego`, `gospo­darek`, `dzieu­syna` — `0` in sample).
- **Full-DB junk / extraction noise:**
  - `entries.non_target_script`: `473` rows (predominantly valid period-bearing abbreviations like `pl.`, `s.a.`, `etc.`, `r.`, `tel.`, `itd.` and technical tokens like `mp3`, `c++`).
  - `entries.punct_or_digit_only`: `4` rows (`'`, `„ ”`, `» «`, `´`).
  - `senses.boilerplate`: `8` scanner hits (`7` false positives on English `"see you/ya"` / `"see Naples"` in `nara`, `naura`, `do zobaczenia`, `na razie`, `piona`, `do zobaczenia później`, `zobaczyć neapol i umrzeć`; `1` genuine `See also: Kiszka, kiszką, and Kiszką` on `giska`, which also has empty-target `"alternative form of"` at `S0–S1`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-pl.txt` and rank `senses` (`sensesRanked = true`):**
   - Prioritize core prepositions/conjunctions (`w`, `i`, `z`, `o`, `a`, `u`) ahead of `[character]` definitions, restore missing `[conj] and` / `[particle] also, even` on `#002 i` and `[intj] OK` on `#166 ok`, give `#150 prostu` a direct `"simply, just (in po prostu)"` gloss, and rank modern lexical meanings ahead of `pan` (Greek god), `oraz` (archaic adv), `bez` (botanical), `była` (slang noun), `mu` (`moo`), `dnia` (adv), `je` (`ey!`), `miał` (`dust`), `moja` (`wife`), `musi` (dialectal particle), `wiesz` (`wszystek`), `zbyt` (`sale`), `da` (interjection), `dobre` (substantivized noun), `rady` (obsolete `rad`), `podoba` (obsolete noun), and `działa` (`cannon`).
   - Ranking `entries` also fixes `10` of the `12` broken `inflections` links via `ORDER BY (e.rank IS NULL), e.rank, i.rowid` (`ma -> mieć`, `mam/mamy -> mieć`, `ludzie -> człowiek`, `lepiej -> dobrze`, `razy/razie -> raz`, `rady -> rada`, `działa -> działać`, plus `oni` over `one` on `ich`/`nich`/`nimi` once `oni` outranks `one`).
2. **Fix Polish `inflections` extraction in `scripts/build-dictionary.ts`:**
   - Filter out bogus gender-tag inflections (`in -> cłapok`, `in -> dziylec` with `type='masculine'`), prefer base pronoun lemma `ja` over clitic/dialectal variants `my`/`mi` on `#029 mi` and `#030 mnie`, and prune noisy `alternative`/`masculine` reverse links (`do -> dość`, `od -> ode`, `ja -> jo`, `pan -> pani`, `także -> tak że`).
3. **Clean remaining template/markup/encoding leaks and add dotless `np` alias:**
   - Drop or expand unrendered `Template:syn of` on `#182 stanie` `S0` and `{{syn of|...` on `powstać`, strip the stray `[[` / `]]` tokens across the `10` affected `senses.gloss` rows (including `#299 prawda` `S8`) and `1` `etymology` (`memfis`), strip `U+2060`/`U+202C`/`U+00AD` across `entries.etymology`, `senses.gloss`, and `inflections.form`, ensure `#001 w` (`/v/`) and `#007 z` (`/z/`) carry their preposition IPAs, and add a dotless alias for `np` -> `np.`.
