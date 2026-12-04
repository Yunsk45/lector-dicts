# Finnish (`fi`) Dictionary Quality Audit

- **Language:** Finnish (`fi`)
- **Release tag:** `dict-fi-2026-11-13`
- **SHA-256:** `cf4af1f9cda34353b913fd541f6581952453e85d0728f66e9585d430cf31943d`
- **File size:** `524.59 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Finnish.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `251,209` entries · `317,413` senses · `4,451,911` inflections · `84,230` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-fi.txt` (`#001` `ja` at `R1` through `#500` `tekemään` at `R503`; `100%` resolved via `EXACT` match in `entries`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **46 / 500** | Distinct sampled entries with `>= 1` defect (`5` overlap two categories) |
| **Sample defect rate** | **9.20%** (`9.2%`) | 95% Wilson CI: **[6.97%, 12.05%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **22 / 500** (`4.40%`) | Proper-noun & homograph hijacks (`asia`, `oman`, `voi`, `jota`, `maan`, `syy`), postposition/adverb overrides, restroom signs |
| 2. `wrong_pos` | **2 / 500** (`0.40%`) | Non-lexical `name` POS overriding core common vocabulary (`#176 asia`, `#207 oman`) |
| 3. `broken_lemma_or_inflection_link` | **27 / 500** (`5.40%`) | Pronoun paradigm collisions (`me`/`te`/`he` 10, `ne` 8, `mi` 4) + `5` unranked `rowid` homograph losses |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, boilerplate-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, raw markup, HTML entities, stray invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | **99.4%** (`497 / 500`) | `497` exact hits, `0` inflection-only hits, `3` unresolved (`the`, `of`, `pohjois`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `ja` at `R1` through `#500` `tekemään` at `R503`) of `/tmp/lector-dict-audit/bundles/fi-top500.txt`, drawn sequentially from `scripts/coverage-corpus-fi.txt` (`4,979` lowercase tokens from `wordfreq-fi`, Finnish alphabet + hyphen), skipping `3` unresolved raw tokens (`R188 the`, `R316 of`, `R417 pohjois`). All `500` sampled entries resolved via `EXACT` match in `entries`.
- **Direct SQLite inspection:** Every sampled entry `#001`–`#500` was inspected line-by-line, and all multi-POS entries, full sense lists, `form-of` targets, IPAs, `etymology`, `related_forms`, and all outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were verified read-only against `/tmp/lector-dict-audit/dbs/dictionary-fi.db`.
- **Automated flag calibration (`FLAGS` used strictly as leads):**
  - **`DANGLING_COLON` (`9` flagged):** Every flagged entry (`#008 ole`, `#044 saa`, `#155 voisi`, `#174 tiedä`, `#223 katso`, `#249 tarvitse`, `#407 anna`, `#414 pidä`, `#426 tulisi`) is a valid multi-row Wiktionary header (`"inflection of <lemma>:"`) immediately followed at `S1+` by grammatical sub-tags under the same POS, with existing target lemmas (`0` colon defects; `#086 jonka` and `#332 minkä` additionally emit a harmless unpunctuated duplicate `S0` header before `S1`).
  - **`AFFIX_LEMMA_INFL` (`12` flagged):** Finnish Wiktionary's defective adverb/postposition declension tables place bound combining stems (`taka-`, `vasta-`, `ylä-`, `esi-`, `lähi-`, `pika-`, `ulko-`, `kauko-`) in `inflections` for spatial/temporal adverbs and postpositions (`#091 taas`, `#105 vastaan`, `#109 yli`, `#120 edes`, `#214 yleensä`, `#218 lähes`, `#237 takaisin`, `#347 pian`, `#377 ulos`, `#421 lähellä`, `#439 takana`, `#489 kauan`). All `8` bound stems exist in `entries` with accurate glosses, and all `12` sampled words are base adverbs/postpositions resolved via `EXACT` lookup rather than inflecting from another lemma (`0` broken surface links; noisy `taa`/`pia` incoming tie-breaks are noted under Structural Health).
  - **`FORM_OF_MISSING_TARGET` (`2` flagged):** `#098 ettei` (`contraction of että + ei, literally “that not”...`) is a self-contained contraction gloss (`että` and `ei` both exist), and `#500 tekemään` (`illative of third active infinitive of tehdä`) falls back cleanly at runtime in `ReaderApp` via `selectFirstInflectionLemma("tekemään") -> tehdä` (`rowid=26289`; `0` broken links).
  - **`LETTER_OR_CHAR_S0` (`7` flagged):** All `7` single-letter corpus tokens (`#142 n`, `#166 a`, `#232 d`, `#252 s`, `#458 t`, `#464 i`, `#476 e`) arise from `wordfreq` period/hyphen/apostrophe splitting (e.g., `n.`, `s.`, `t.`, `e-kirje`, `A-oikeudet`, `’s`, Roman numerals, or English leaks) rather than standalone Finnish words. Each carries an accurate Finnish `[character]` definition and is **not** penalized.
  - **`PROPER_NOUN_S0` (`5` flagged) & `ABBREV_S0` (`3` flagged):** Genuine top-500 Finnish proper nouns (`#167 helsingin`, `#200 helsinki`, `#284 euroopan`) and standard Finnish dotless abbreviations (`#478 klo` = *kello*, `#440 to` = *torstai* `"Thu"`, plus `#275 esim` `"for example"` and loanword `#361 in` `"in fashion"`) are valid. Conversely, **`#176 asia`** (`Asia`, Roman province), **`#207 oman`** (`Oman`, country), and **`#121 mm`** (`abbreviation of maustemitta` `"1 ml"`) hijack core Finnish vocabulary and **are** flagged.
  - **Valid polysemy & transparent case-form postpositions excluded:** Common dual-POS words whose `S0` is itself an everyday living meaning in modern Finnish—`#046 pitää` (`to hold` before `to like`/`must`), `#083 juuri` (`root` before `just`), `#090 lisäksi` (`translative of lisä` = `addition` before `in addition`), `#092 tuli` (`fire` before `came`), `#115 suomi` (`Finnish` before `Finland`), `#169 samalla` (`adessive of sama` = `same` before `simultaneously`), `#198 aikaan` (`illative of aika` = `time` before `at the time of`), `#287 jää` (`ice` before `stays`), `#311 totta` (`[intj] true!` before `tosi` — flagged only under Category 3 for `toi`), `#320 halua` (`desire` before `want`), `#323 mielestä` (`elative of mieli` = `mind` before `in one's opinion`), `#324 muista` (`other` before `remember`), `#337 uusia` (`to renew` before `new`), `#346 perusteella` (`adessive of peruste` = `grounds` before `based on`), `#353 päivää` (`hello!` before `day`), `#367 toimi` (`task` before `acted`), `#384 tee` (`tea` before `do!`), `#404 usko` (`faith` before `believe`), `#423 pitkään` (`illative of pitkä` = `long` before `for long`), `#449 kohta` (`spot, point` before `soon`), `#469 omaa` (`own` before `possess`), `#472 seuraa` (`company` before `follows`), `#484 yhteydessä` (`inessive of yhteys` = `connection` before `in connection with`), `#485 apua` (`help!` before `help`)—are excluded per the polysemy rubric.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 22 / 500)

Zero entries have `0` senses or empty glosses, and all `9` colon-header inflection blocks expand cleanly at `S1+`. However, **22 sampled entries** place a rare/archaic/dialectal homograph, foreign proper name, obscure culinary abbreviation, restroom-signage interjection, or literal etymological noun case form at `sort_order = 0` ahead of the core Finnish meaning because `ranked_entries = 0` (`sensesRanked = false`).

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | ---: | --- | --- | --- |
| `#015` | 15 | `voi` | `[noun] butter` (`S1–S2 [intj] oh, bloody, damn / poor`) | `[verb] third-person singular indicative present of voida` (`can, may`, `S3`) |
| `#018` | 18 | `kuin` | `[conj] as if` (rare/elliptical without `ikään`) | `[particle] than` / `as, like` (`S1–S3`) |
| `#040` | 40 | `jälkeen` | `[noun] illative singular of jälki` (`track, trail`) | `[postp] after, since, following` (`S1–S3`) |
| `#116` | 116 | `vuotta` | `[noun] abessive singular of vuo` (`without a stream`) | `[noun] partitive singular of vuosi` (`years`, `S1`) |
| `#121` | 121 | `mm` | `[noun] abbreviation of maustemitta` (`1 ml` spice measure) | `[adv] muun muassa` (`mm.`, `inter alia`, `S1`) / `millimetre` / `MM` (`S2`) |
| `#175` | 175 | `välillä` | `[noun] adessive singular of väli` (`gap, interspace`) | `[postp] between, among` (`S2–S3`) / `[adv] occasionally, at times` (`S1`) |
| `#176` | 176 | `asia` | `[name] Asia, a province of the later Roman Republic...` (`S0–S4`) | `[noun] matter, issue, affair, concern, thing` (`S5–S8`) |
| `#184` | 184 | `jota` | `[noun] iota (ninth letter in Greek alphabet)` | `[pron] partitive singular of joka; who, whom, which, that` (`S1`) |
| `#197` | 198 | `voit` | `[noun] nominative plural of voi` (`butters`) | `[verb] second-person singular present/past indicative of voida` (`you can`, `S1`) |
| `#207` | 208 | `oman` | `[name] Oman (a country in West Asia in the Middle East)` | `[adj] genitive singular of oma` (`one's own`, `S1`) |
| `#209` | 210 | `suurin` | `[adj] instructive plural of suuri` | `[adj] superlative degree of suuri` (`biggest, largest, greatest`, `S1`) |
| `#281` | 282 | `päälle` | `[noun] allative singular of pää` (`onto the head`) | `[postp] on(to), on (top of)` / `[adv] on` (`S1–S4`) |
| `#303` | 304 | `maan` | `[adv] An intensifier, chiefly used before a -sti adverb or adjective; so, very` | `[noun] genitive singular of maa` (`of the country, land`, `S1`) |
| `#315` | 317 | `sijaan` | `[noun] illative singular of sija` (`place, stead`) | `[postp] instead of` (`S1`) |
| `#340` | 342 | `häntä` | `[noun] a narrow tail (e.g., of most mammals)` (`S1` ogonek, `S2` genitalia) | `[pron] partitive singular of hän` (`him, her`, `S3`) |
| `#345` | 347 | `paremmin` | `[adj] instructive plural of parempi` | `[adv] better (comparative degree of hyvin (“well”))` (`S1`) |
| `#352` | 354 | `lopulta` | `[noun] ablative singular of loppu` (`end`) | `[adv] at last, eventually, finally, in the end` (`S1–S2`) |
| `#386` | 388 | `verran` | `[noun] genitive singular of verta` (`match`, idiomatic/archaic) | `[postp] much, about, the ... amount` (`S1`) |
| `#397` | 399 | `naiset` | `[intj] ladies (used to mark toilets and similar installations to be for women only)` | `[noun] nominative plural of nainen` (`women`, `S1`) |
| `#400` | 402 | `puolesta` | `[adj] elative singular of puoli` (`half`) | `[postp] on behalf of, for, in favor of` (`S2–S3`) |
| `#481` | 484 | `miehet` | `[intj] gentlemen (used to mark toilets and similar installations to be for men only)` | `[noun] nominative plural of mies` (`men`, `S1`) |
| `#498` | 501 | `syy` | `[noun] fibre, filament` (`S1` wood grain, `S2` bodily fibre) | `[noun] cause, reason, fault` (`S3–S5`) |

*(Downstream impact: Because `#176 asia` and `#498 syy` fail at `S0`, lemma previews via `form-of` / `inflections` for `#265 asiaa`, `#293 asioita`, `#368 asiasta`, `#408 asiat`, `#429 asian`, and `#499 syytä` display `Asia (Roman province)` and `fibre, filament` instead of `matter/thing` and `cause/reason`. Additionally, `#184 jota` exposes the hijacking Greek-letter IPA `/ˈjoːtɑ/` instead of short-vowel `/ˈjotɑ/`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 2 / 500)

Two top-500 common Finnish words receive the non-lexical `name` POS tag at `sort_order = 0` due to homograph and case-folding collisions with foreign proper names. Zero entries in the sample (or full DB) have `NULL`, empty, or invalid POS tags, and zero entries have a POS tag directly contradicting `S0.gloss`. *(Entries whose `S0.pos` is a valid lexical POS matching a minor homograph—including `#121 mm` `[noun]`, `#397 naiset` `[intj]`, `#481 miehet` `[intj]`, and `#400 puolesta` `[adj]`—are counted under Category 1 only per the POS rubric.)*

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#176` | 176 | `asia` | `name` (`Asia, a province of the later Roman Republic...`) | `noun` (`matter, issue, affair, thing`) |
| `#207` | 208 | `oman` | `name` (`Oman (a country in West Asia in the Middle East)`) | `adj` (`genitive singular of oma`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 27 / 500)

There are `0` orphaned `inflections` rows, `0` links to zero-sense entries, `0` self-loops, and `0` broken `form-of` targets on valid inflections in the sample. However, **27 inflected surface forms** resolve to a wrong, mismatched-number, or obscure homograph lemma when `inflections` is ordered by `(e.rank IS NULL), e.rank, i.rowid LIMIT 1`:

- **Personal-pronoun paradigm cross-links (`10`):** Unified Finnish Wiktionary pronoun declension tables emit singular forms under plural `me` ("we", `25` rows), `te` ("you" pl., `25` rows), and `he` ("they", `40` rows) ahead of `minä` ("I"), `sinä` ("you" sg.), and `hän` ("he/she"):
  - `#052 R52 hänen` -> `he` (`rowid=3565`, `genitive,singular`) ahead of `hän` (`rowid=3566`)
  - `#182 R182 hänet` -> `he` (`rowid=3574`, `accusative,singular`) ahead of `hän` (`rowid=3575`)
  - `#262 R263 minun` -> `me` (`rowid=3635`, `genitive,singular`) ahead of `minä` (`rowid=3636`)
  - `#340 R342 häntä` -> `he` (`rowid=3569`, `partitive,singular`) ahead of `hän` (`rowid=3570`)
  - `#363 R365 minulle` -> `me` (`rowid=3668`, `allative,singular`) ahead of `minä` (`rowid=3669`)
  - `#374 R376 sinun` -> `te` (`rowid=265`, `genitive,singular`) ahead of `sinä` (`rowid=266`)
  - `#396 R398 minulla` -> `me` (`rowid=3660`, `adessive,singular`) ahead of `minä` (`rowid=3661`)
  - `#454 R457 minua` -> `me` (`rowid=3639`, `partitive,singular`) ahead of `minä` (`rowid=3640`)
  - `#493 R496 minusta` -> `me` (`rowid=3651`, `elative,singular`) ahead of `minä` (`rowid=3652`)
  - `#497 R500 sinulle` -> `te` (`rowid=309`, `allative,singular`) ahead of `sinä` (`rowid=310`)
- **Demonstrative `se` vs plural `ne` paradigm collisions (`8`):** Plural `ne` (`nominative plural of se: they, those`) carries `31` `inflections` rows including singular case forms of `se` (`rowid 8627..8690`), beating `se` on all `8` singular inflections in the top 500:
  - `#017 R17 sen` -> `ne` (`rowid=8627`, `genitive,singular`) ahead of `se` (`rowid=8628`)
  - `#023 R23 sitä` -> `ne` (`rowid=8642`, `partitive,singular`) ahead of `se` (`rowid=8643`)
  - `#035 R35 siitä` -> `ne` (`rowid=8664`, `elative,singular`) ahead of `se` (`rowid=8665`)
  - `#074 R74 sillä` -> `ne` (`rowid=8681`, `adessive,singular`) ahead of `se` (`rowid=8682`)
  - `#084 R84 siinä` -> `ne` (`rowid=8653`, `inessive,singular`) ahead of `se` (`rowid=8654`)
  - `#095 R95 siihen` -> `ne` (`rowid=8675`, `illative,singular`) ahead of `se` (`rowid=8676`)
  - `#473 R476 siltä` -> `ne` (`rowid=8685`, `ablative,singular`) ahead of `se` (`rowid=8686`)
  - `#496 R499 sille` -> `ne` (`rowid=8689`, `allative,singular`) ahead of `se` (`rowid=8690`)
- **Interrogative/relative `mikä` hijacked by poetic/dialectal stub `mi` (`4`):** Stub `mi` (`alternative form of mikä`, absent from top-5000 corpus) precedes `mikä` (`R60`) in `rowid` order:
  - `#024 R24 mitä` -> `mi` (`rowid=1351`, `partitive,singular`) ahead of `mikä` (`rowid=1352`)
  - `#132 R132 missä` -> `mi` (`rowid=1360`, `inessive,singular`) ahead of `mikä` (`rowid=1361`)
  - `#173 R173 mistä` -> `mi` (`rowid=1368`, `elative,singular`) ahead of `mikä` (`rowid=1369`)
  - `#304 R305 mihin` -> `mi` (`rowid=1375`, `illative,singular`) ahead of `mikä` (`rowid=1376`)
- **Non-pronoun unranked `rowid` homograph collisions (`5`):**

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#116` | 116 | `vuotta` | `rowid=66449 -> vuo (abessive,singular)` (`[noun] stream, river`) | `vuosi` (`rowid=66450`, `[noun] year`) |
| `#197` | 198 | `voit` | `rowid=9655 -> voi (nominative,plural)` (`[noun] butter`) | `voida` (`rowid=9656`, `[verb] can, to be able to`) |
| `#311` | 312 | `totta` | `rowid=49355 -> toi (abessive,singular)` (`[pron] synonym of tuo (“that”)`) | `tosi` (`rowid=49356`, `[adj] true`) |
| `#389` | 391 | `avulla` | `rowid=55374 -> avu (adessive,singular)` (`[noun] virtue, commodity`) | `apu` (`rowid=55375`, `[noun] help, aid`) |
| `#405` | 407 | `voin` | `rowid=9657 -> voi (accusative,genitive,singular)` (`[noun] butter`) | `voida` (`rowid=9659`, `[verb] can, to be able to`) |

*(Note: Non-inflected base lemmas resolved via `EXACT` match—including pronouns `#005 se`, `#012 hän`, `#028 tämä`, `#100 he`, `#130 minä`, `#141 me`, `#336 sinä` and adverbs/conjunctions/nouns `#004 että -> esi`, `#007 mutta -> mää`, `#013 jos -> joka`, `#018 kuin -> kuu`, `#019 tai -> taa`, `#041 miten -> mi`, `#055 aina -> aa`, `#068 näin -> nähdä`, `#073 siis -> ne`, `#088 miksi -> mi`, `#091 taas -> taa`, `#110 siellä -> ne`, `#170 silloin -> ne`, `#176 asia -> as`, `#236 siksi -> ne`, `#243 sinne -> ne`, `#259 ensi -> enti`, `#331 maksaa -> maksa`, `#339 ainoa -> aino`, `#347 pian -> pia`, `#348 tosin -> tosa [Japanese fighting dog]`, `#401 sieltä -> ne`, `#418 vuosi -> vuoti`, `#468 oikea -> oieta`—also carry noisy incoming `inflections` rows masked by exact headword lookup and are noted here rather than counted as broken surface links.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled key represents a genuine Finnish word, inflected form, standard abbreviation (`mm`, `esim`, `to`, `klo`), loanword (`in`), proper name (`helsinki`, `euroopan`), or `wordfreq` single-letter corpus fragment (`n`, `a`, `d`, `s`, `t`, `i`, `e`) with valid English glosses.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are valid NFC UTF-8, and zero sampled rows across `entries` (`word`, `ipa`, `etymology`), `senses` (`pos`, `gloss`), `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, or stray control/invisible characters.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-fi.txt` (`4,979` tokens from `wordfreq-fi`).
- **Raw top-500 coverage:** **99.4%** (`497 / 500` resolved via `EXACT` lookup, `0` `INFL`-only hits, `3` unresolved).
- **Unresolved tokens (`3`):**
  1. `R188 the` — English definite article leaking into `wordfreq-fi`.
  2. `R316 of` — English preposition leaking into `wordfreq-fi`.
  3. `R417 pohjois` — Hyphen-split combining prefix from compounds such as *Pohjois-Suomi* / *Pohjois-Korea*; `pohjois-` exists in `entries` (`[adj] combining form of pohjoinen (“north”): north, northern`) alongside `pohjoinen`, while bare `pohjois` without hyphen is absent.
- **Estimates:** `raw_unresolved = 3`, `genuine_missing_estimate = 0`, `agglutinative_or_clitic_estimate = 1` (`pohjois` for `pohjois-`).
- **IPA coverage in sample:** `372 / 500` (`74.4%`) entries carry IPA; `128 / 500` (`25.6%`, predominantly inflected forms) have `NULL` IPA.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking (`251,209` entries, `317,413` senses, `4,451,911` inflections, `84,230` related forms):**
  - `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `251,209` entries).
  - **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS tags, `0` orphaned `inflections` rows, `0` inflections pointing to zero-sense entries, and `0` self-loop `inflections` rows.
- **Inflection tag & paradigm health (`4,451,911` rows):**
  - `0` `table-tags` / `inflection-template` rows, `0` bare `form` rows, `0` `error-unknown-tag` rows, and `0` `multiword-construction` rows.
  - `65` `error-unrecognized-form` rows (valid colloquial/compound/interrogative forms attached to `joku`, `olla`, `jokin`, `haluta`, `mennä`, `nähdä`, `panna`, `tulla`, `missä`, `mistä`, `mihin`, `minne`), `193` `canonical` rows, and `3,676` `alternative` rows.
  - **Pronoun paradigm inflation:** Unified declension templates emit `25`–`57` `inflections` rows per pronoun (`minä` 57, `he` 40, `se` 32, `tämä` 32, `ne` 31, `nämä` 31, `sinä` 31, `nuo` 30, `tuo` 29, `hän` 25, `me` 25, `te` 25, `mi` 15, `mikä` 14), causing plural/variant keys (`me`, `te`, `he`, `ne`, `mi`) to intercept singular forms of `minä`, `sinä`, `hän`, `se`, and `mikä`.
- **Full-DB encoding scan (none in top-500 sample):**
  - `entries.etymology:control_or_invisible` (`9` entries): `6` with `U+00AD` (SOFT HYPHEN) in `rapa`, `vehje`, `luhistaa`, `räkittää`, `tiernapoika`, `vilhonvuori`; `3` with `U+2060` (WORD JOINER) in `sevilla`, `kserkses`, `ugarit`.
  - `senses.gloss:control_or_invisible` (`3` senses): `U+00AD` (SOFT HYPHEN) in `bombata` (`to photo­bomb`), `liudentumattomuus`, and `palatalisoitumattomuus`.
  - `entries.etymology:wiki_markup` (`2` entries): `tynjälä` (`{{|fi|Tyni}}`) and `nurmiainen` (`[[Luumäki]`).
  - `senses.gloss:wiki_markup` (`1` sense): `puurtaa` (`to work hard, [[toil], bang away`).
  - `0` `U+FFFD`, `0` mojibake, `0` HTML tags/entities, `0` non-NFC `entries.word` keys, and `0` trailing footnote-digit rows in `related_forms`.
- **Full-DB junk / extraction anomalies (none in top-500 sample):**
  - `entries.non_target_script` (`751` entries): period-terminated abbreviations (`mm.`, `jne.`, `pl.`, `u.s.a.`, `v.`, `gen.`), multi-word phrases (`sekä ... että`), and slash forms (`ja/tai`, `p/e-luku`, plus subpage key `i/languages a to l`).
  - `entries.punct_or_digit_only` (`11` entries): `24/7`, `'`, `-`, `’`, `112`, `”`, `‐`, `:`, `1000.`, `100.`, etc.
  - `senses.stub_lt2` (`1` sense): `ma` `S1: "I"` (valid 1-character English pronoun).
  - `senses.boilerplate` (`10` senses): `7` valid `"see ..."` English glosses (`nääs`, `näkemiin`, `nähdään`, `istuin`, `piispanistuin`, `huomiseen`, `jälleennäkemisiin`) and `3` cross-reference boilerplate pointers (`pihti: See pihdit...`, `uusrikas: see uusrikkaat`, `uusköyhä: see uusköyhät`).
- **Full-DB IPA coverage:** `172,399 / 251,209` (`68.63%`) entries carry non-NULL IPA (`78,810` lack IPA).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-fi.txt` and filter pronoun paradigm cross-links:**
   - Separating singular vs plural Wiktionary pronoun tables during Finnish `kaikki` ingestion (so plural `me`/`te`/`he`/`ne` do not emit singular `inflections` rows, and poetic `mi` ranks behind `mikä`) eliminates `22` of the `27` broken top-500 inflection links (`sen`, `sitä`, `mitä`, `siitä`, `hänen`, `sillä`, `siinä`, `siihen`, `missä`, `mistä`, `hänet`, `minun`, `mihin`, `häntä`, `minulle`, `sinun`, `minulla`, `minua`, `siltä`, `minusta`, `sille`, `sinulle`).
   - Populating `entries.rank` also resolves the `5` non-pronoun `rowid` homograph collisions (`vuotta -> vuosi`, `voit -> voida`, `totta -> tosi`, `avulla -> apu`, `voin -> voida`) as well as noisy incoming links (`tosin -> tosi`, `pian -> pika-`).
2. **Rank `senses.sort_order` by modern Finnish usage and deprioritize proper-noun/signage/etymological overrides:**
   - Promote core nouns/adjectives/verbs/particles (`asia`, `oman`, `voi`, `kuin`, `jota`, `voit`, `suurin`, `maan`, `häntä`, `paremmin`, `naiset`, `miehet`, `syy`, `vuotta`), grammaticalized postpositions/adverbs (`jälkeen`, `välillä`, `päälle`, `sijaan`, `lopulta`, `verran`, `puolesta`), and standard abbreviation meanings (`mm` = `muun muassa` / `millimetri` / `MM` ahead of `maustemitta`).
   - Recompute entry-level IPA from the primary sense block on homographs (`#184 jota` `/ˈjotɑ/` instead of `/ˈjoːtɑ/`).
3. **Improve `parseFormOfGloss` / compound-prefix handling and scrub minor full-DB markup:**
   - Support multi-clause Finnish `form-of` glosses (`illative of third active infinitive of tehdä` on `#500 tekemään`, plus semicolon-annotated glosses like `tällä` and `aiemmin`) and strip trailing hyphens when matching combining prefixes (`pohjois` -> `pohjois-`).
   - Strip `U+00AD` / `U+2060` (`12` DB-wide rows), fix the `3` raw wiki markup strings (`puurtaa`, `tynjälä`, `nurmiainen`), and remove `i/languages a to l` plus standalone punctuation/digit entries (`11` rows).
