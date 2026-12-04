# Korean (`ko`) Dictionary Quality Audit

- **Language:** Korean (`ko`)
- **Release tag:** `dict-ko-2026-11-13`
- **SHA-256:** `3b0fd3943da5deac9ac1bfe7fb287c1a14017b105cd40d7d0779efaa322deba5`
- **File size:** `49.38 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Korean.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `51,632` entries · `67,509` senses · `359,407` inflections · `21,082` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-ko.txt` (cutoff rank `R1117`; `377` `EXACT` + `123` `INFL`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **58 / 500** | Distinct sampled entries with `>= 1` defect (`4` overlap 2 categories; `3` overlap 3 categories) |
| **Sample defect rate** | **11.60%** (`11.6%`) | 95% Wilson CI: **[9.08%, 14.70%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **43 / 500** (`8.60%`) | Archaic/rare Sino-Korean homographs, Hangul jamo names (`가`, `와`, `에`), proper names (`가야`, `가자`), dialect/profanity (`아이가`, `년`, `보지`), boilerplate stubs |
| 2. `wrong_pos` | **10 / 500** (`2.00%`) | `suffix`/`symbol`/`character`/`name` on top-500 words (`7`) + direct `noun` contradictions (`가지고`, `딱`, `점점`) |
| 3. `broken_lemma_or_inflection_link` | **14 / 500** (`2.80%`) | Verb adnominal hijacks on pronoun/noun eojeols (`11`), `eumhun` Hanja hijacks (`먹을->喫`, `집을->扠`), `마라->마다` (`1`) |
| 4. `junk_entry` | **1 / 500** (`0.20%`) | `#177 는`: all 3 senses are bare `"See the entry at -는..."` boilerplate stubs with zero English glosses |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero corruptions (`#241 물` paired `U+2060` around `/⁠muke⁠/` in `etymology` verified benign; `0` `U+FFFD`/mojibake/markup) |
| **Top-500 raw coverage** | **67.8%** (`339 / 500`) | `225` exact hits, `114` inflection hits, `161` unresolved (`159` agglutinative/clitic/contracted + `2` missing particle lemmas) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `나는` at `R1` through `#500` `드세요` -> `드시다` at `R1117`) of `/tmp/lector-dict-audit/bundles/ko-top500.txt`, drawn from `scripts/coverage-corpus-ko.txt` (`5,000` Tatoeba Korean eojeol tokens). Because Wiktionary omits noun/pronoun + particle combinations from `inflections` (enumerating verbal/adjectival conjugations and Sino-Korean/Hanja variants instead), `161` of the top `500` raw corpus tokens were unresolved by direct SQL lookup and `123` sampled entries arrived via `INFL(...)` resolution.
- **Direct SQLite verification:** Every sampled entry `#001`–`#500` was inspected line-by-line, and all multi-sense entries, suspicious `S0` glosses, `form-of` targets, `entries.ipa`, `entries.etymology` codepoints, `related_forms`, and all `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were queried read-only against `/tmp/lector-dict-audit/dbs/dictionary-ko.db`.
- **Automated flag calibration (`FLAGS` treated as leads only):**
  - **`LETTER_OR_CHAR_S0` (`3` flagged):** All three flagged entries—`#113 가` (`[symbol]`), `#226 喫` (`[character]` via `INFL(먹을)`), and `#307 扠` (`[character]` via `INFL(집을)`)—are genuine defects where a non-lexical symbol or Hanja character hijacks a top-500 word or verb inflection.
  - **`JUNK_BOILERPLATE` (`1` flagged):** `#177 는` is a true defect whose three senses are exclusively `"See the entry at -는..."` boilerplate pointers with zero English glosses.
  - **Valid proper nouns, close polysemy, & valid Korean nominalized adverbs excluded:** Top-500 proper names (`#267 한국`, `#276 프랑스`, `#353 크리스마스`, `#360 일본`, `#371 캐나다`, `#425 호주`, `#499 미국`), valid close polysemy on common everyday meanings (`#002 그`, `#012 안` `"inside"` / `"not"`, `#026 네` `"four"` / `"yes"` / `"your"`, `#030 해` `"Sun"` / `"year"` / `"do"`, `#044 제`, `#071 적`, `#075 저`, `#120 보고`, `#142 살`, `#153 안다`, `#158 새`, `#168 중`, `#169 볼`, `#174 타고 -> 타다`, `#178 가요`, `#181 쓰고 -> 쓰다`, `#189 올`, `#191 은`, `#201 이다`, `#213 지`, `#251 막`, `#270 한번`, `#272 거지`, `#319 서`, `#350 안녕`, `#430 써`, `#454 대`, `#460 과`), and valid Korean nominal/time/quantity words (`#084 이제`, `#121 거의`, `#183 혼자`, `#342 요즘`, `#432 며칠`, `#486 얼마`) are not penalized. Likewise, `#209 INFL(산다) -> 사다` (`to buy` vs `살다` `to live`) and `#465 INFL(숨을) -> 숨다` (`to hide` vs `숨 + 을`) represent genuine common verb inflections rather than unrelated homographs.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 43 / 500)

Zero entries have `0` senses or empty glosses. However, **43 sampled entries** fail at `sort_order = 0` because `sensesRanked = false` preserves Wiktionary alphabetical POS/etymology ordering and omits clitic-attached or conjugated meanings shadowed by exact homographs:

- **Rare/archaic Sino-Korean, technical, or dialectal homographs shadowing high-frequency standalone words or inflections (`33`):** `#009 내`, `#015 거야`, `#016 우리`, `#020 할`, `#029 걸`, `#045 못`, `#061 하지`, `#063 마`, `#064 건`, `#080 년`, `#092 위해`, `#107 갈`, `#126 일이`, `#134 널`, `#137 본`, `#200 의`, `#212 좋아요`, `#217 분`, `#227 대한`, `#239 명`, `#257 하면`, `#259 나랑`, `#261 먹지`, `#269 개가`, `#277 해도`, `#325 해서`, `#369 을`, `#400 자`, `#423 대체`, `#435 보지`, `#443 아이가`, `#457 당장`, `#477 가도` (plus `3` Hangul jamo/symbol hijacks `#113 가`, `#136 와`, `#392 에`; `3` boilerplate stubs `#053 다`, `#177 는`, `#328 앞에서`; `2` proper-name hijacks `#228 가야`, `#232 가자`; and `2` `eumhun` Hanja character hijacks `#226 喫`, `#307 扠` = `43`).

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | ---: | --- | --- | --- |
| `#009` | 9 | `내` | `[noun] stream, brook` (`S1` smell; `S2–S3` `I`/`my`) | `[det]` `my` / `[pron]` `I` (before `-가`) |
| `#015` | 16 | `거야` | `[noun] last night, yesterday evening` (sole sense) | `[noun]` contraction of `것이야` (`will / it is...`) |
| `#016` | 17 | `우리` | `[noun] cage, pen, coop, enclosure` (`S2` `we, us`) | `[pron]` `we, us; our` |
| `#020` | 22 | `할` | `[noun] a tenth` (sole sense) | `[verb]` future adnominal of `하다` (`going to do`) |
| `#029` | 33 | `걸` | `[noun] 3 points in yunnori` (`S1` `것을`; `S2` `걸다`) | `[noun]` accusative contraction of `것을` |
| `#045` | 57 | `못` | `[noun] nail, peg, spike` (`S1` callus; `S2` pond; `S3` `cannot`) | `[adv]` `cannot, unable to` |
| `#053` | 68 | `다` | `[suffix] For the verb-final suffix, see the entry at -다 (-da).` | `[adv]` `all, completely` (`S1`) |
| `#061` | 83 | `하지` | `[noun] summer solstice` (`S1` `hajj`; omits `하다 + -지`) | `[verb]` stem of `하다` + `-지` (`do [neg./conn.]`) |
| `#063` | 87 | `마` | `[noun] jinx; devil, demon` (`S1–S4` yam/hemp/south/mi; `S5` `말다`) | `[verb]` informal imperative of `말다` (`don't!`) |
| `#064` | 88 | `건` | `[verb] past determinative of 걸다` (`S2` topic-marked `거`) | `[noun]` topic-marked contraction of `것은` |
| `#080` | 110 | `년` | `[noun] bitch, bastard` (`S1–S2` `year`) | `[counter]` / `[noun]` `year` |
| `#092` | 128 | `위해` | `[noun] harm; danger` (`S1` `Weihai`; masks `INFL` `위하다`) | `[verb]` / `[prep]` `for, for the sake of` (`위하다`) |
| `#107` | 153 | `갈` | `[noun] common reed` (`S1–S4` autumn/tenon/study; `S5` `가다`) | `[verb]` future adnominal of `가다` (`going to go`) |
| `#113` | 162 | `가` | `[symbol] The first syllable in the standard ordering (가나다순)...` | `[verb]` infinitive of `가다` (`go`) / `[particle]` `-가` |
| `#126` | 185 | `일이` | `[num] one or two` (`一二`; sole sense) | `[noun]` `일` (`work/matter`) + nominative `-이` |
| `#134` | 200 | `널` | `[noun] panel, board, plank` (`S1` seesaw; `S2` coffin; `S3` `너를`) | `[pron]` contraction of `너를` (`you`, acc.) |
| `#136` | 202 | `와` | `[noun] wa (the name of the Hangul jamo “ㅘ”...)` (`S3` `wow`; `S6` `오다`) | `[verb]` infinitive of `오다` (`come`) / `[intj]` `wow` |
| `#137` | 207 | `본` | `[noun] root, basis` (`S1–S2` essence/source; `S11` `보다` past) | `[verb]` past adnominal of `보다` (`seen`) |
| `#177` | 279 | `는` | `[suffix] See the entry at -는- ...` (3 redirect-only stubs) | `[particle]` topic marker (after vowels) |
| `#200` | 318 | `의` | `[noun] righteousness; righteous conduct` (sole sense) | `[particle]` genitive marker (`of`, `'s`, see `-의`) |
| `#212` | 351 | `좋아요` | `[noun] like` (social-media noun; sole sense) | `[adj]` informal polite of `좋다` (`is good / fine`) |
| `#217` | 365 | `분` | `[counter] bun, a unit of measure...` (`S1–S2` 0.3 cm/0.4 g; `S3` `minute`) | `[counter]` `minute` / `[noun]` `person` (honorific) |
| `#226` | 393 | `喫` | `[character] hanja form of 끽 (“eat”)` (via `INFL(먹을)`) | `[verb]` future adnominal of `먹다` (`to eat`) |
| `#227` | 395 | `대한` | `[noun] great khan` (`S1–S6` drought/grudge/remorse; `S9` `대하다`) | `[verb]` `about, regarding` (`대하다`) / `[name]` `Korea` |
| `#228` | 396 | `가야` | `[name] Gaya, an ancient confederacy...` (sole sense) | `[verb]` conditional of `가다` (`must/should go`) |
| `#232` | 404 | `가자` | `[name] Gaza (a city in Palestine)` (sole sense) | `[verb]` formal hortative of `가다` (`let's go!`) |
| `#239` | 421 | `명` | `[noun] name` (bound Sino-Korean `名`; `S1` `Counter for people`) | `[counter]` counter for people |
| `#257` | 464 | `하면` | `[noun] bottom surface` (`S1` conditional of `하다`) | `[verb]` conditional of `하다` (`if one does`) |
| `#259` | 471 | `나랑` | `[noun] country, nation, kingdom` (dialectal `나라`; sole sense) | `[pron]` `with me` (`나 + -랑`) |
| `#261` | 475 | `먹지` | `[noun] carbon paper` (sole sense) | `[verb]` `먹다 + -지` (`eat [neg./conn.]`) |
| `#269` | 491 | `개가` | `[noun] remarriage (by a woman)` (archaic `改嫁`; sole sense) | `[noun]` `개` (`dog`) + nominative `-가` |
| `#277` | 504 | `해도` | `[noun] chart (of the sea)` (sole sense) | `[verb]` concessive of `하다` (`even if / though`) |
| `#307` | 581 | `扠` | `[character] to pick up with one's fingers or a tool` (via `INFL(집을)`) | `[noun]` `집` (`house`) + `-을` / `[verb]` `집다` |
| `#325` | 636 | `해서` | `[noun] regular script` (calligraphy `楷書`; sole sense) | `[verb]` sequential/causative of `하다` (`doing so`) |
| `#328` | 642 | `앞에서` | `[adv] Used other than figuratively or idiomatically: see 앞, 에서.` | `[adv]` `in front of; before` (spatial) |
| `#369` | 736 | `을` | `[noun] B; used to enumerate the second...` (`S1–S2` 2nd heavenly stem) | `[particle]` accusative marker (after consonants) |
| `#392` | 814 | `에` | `[noun] e (the name of the Hangul jamo ‘ㅔ‘...)` (omits `-에`) | `[particle]` `at, in, to` (locative/dative) |
| `#400` | 826 | `자` | `[num] 10²⁴` (`S1` ruler; `S2` Korean foot; omits `자!` / `자다`) | `[intj]` `well, come on!` / `[noun]` `ruler` |
| `#423` | 907 | `대체` | `[noun] main principle; outline` (`S1` almost; `S2` substitute) | `[adv]` `what on earth` / `[noun]` `substitute` |
| `#435` | 930 | `보지` | `[noun] pussy, vulva, vagina` (`S1` preservation; `S2` notice) | `[verb]` `보다 + -지` (`see/watch [neg./conn.]`) |
| `#443` | 960 | `아이가` | `[adj] Plain informal interrogative of 아이다...; isn't it?` | `[noun]` `아이` (`child`) + nominative `-가` |
| `#457` | 1008 | `당장` | `[noun] The exact location.` (`S1` `At once; right now`) | `[adv]` `at once, immediately, right now` |
| `#477` | 1060 | `가도` | `[noun] highway` (literary `街道`; sole sense) | `[verb]` concessive of `가다` (`even if one goes`) |

*(Downstream impact: Because `#016 우리` opens with `cage, pen, coop, enclosure`, `#059 우린` [`topic-marked form of 우리`] resolves to a misleading `우리` lemma card; similarly `#017 좀`, `#076 거`, `#103 뭐`, `#140 줘`, and `#062 누가` resolve cleanly in `S0` while `#050 게`’s `S0` references `거이`, which in `entries` points to `crab` rather than `거 + -이`. Note also `#478 R1061 INFL(실례합니다) -> 실례하다` carries only literal `to be rude` without an `excuse me` gloss.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 10 / 500)

Ten sampled entries violate the strict POS rubric (`0` `NULL`, empty, or invalid POS tags DB-wide):
- **Non-lexical / proper-name POS tags on top-500 words (`7`):**
  - `suffix` (`2`): `#053 다` (`R68`, common adverb `all, completely`), `#177 는` (`R279`, boilerplate pointer stub)
  - `symbol` (`1`): `#113 가` (`R162`, Hangul `가나다순` ordering symbol)
  - `character` (`2`): `#226 喫` (hijacking `R393 먹을`), `#307 扠` (hijacking `R581 집을`)
  - `name` (`2`): `#228 가야` (`Gaya` kingdom hijacking `R396 가야`), `#232 가자` (`Gaza` city hijacking `R404 가자`)
- **Direct POS/gloss contradictions (`3`):** `#091 가지고` (`pos = noun` on `"with; by; by means of"`), `#344 딱` (`pos = noun` on adverbial mimetic `"while colliding together"`), and `#441 점점` (`pos = noun` on adverbial `"gradually, bit by bit"`, whereas `漸漸` in the same DB is tagged `adv`).

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#053` | 68 | `다` | `[suffix]` (`For the verb-final suffix, see the entry at -다 (-da).`) | `adv` |
| `#091` | 127 | `가지고` | `[noun]` (`with; by; by means of`) | `adv` / `postp` / `verb` |
| `#113` | 162 | `가` | `[symbol]` (`The first syllable in the standard ordering (가나다순)...`) | `verb` / `particle` |
| `#177` | 279 | `는` | `[suffix]` (`See the entry at -는- (-neun-, present tense-marking...`) | `particle` |
| `#226` | 393 | `喫` | `[character]` (`hanja form of 끽 (“eat”)`, via `먹을`) | `verb` (`먹다`) |
| `#228` | 396 | `가야` | `[name]` (`Gaya, an ancient confederacy of city-states...`) | `verb` (`가다`) |
| `#232` | 404 | `가자` | `[name]` (`Gaza (a city in Palestine)`) | `verb` (`가다`) |
| `#307` | 581 | `扠` | `[character]` (`to pick up with one's fingers or a tool`, via `집을`) | `noun` (`집`) / `verb` (`집다`) |
| `#344` | 679 | `딱` | `[noun]` (`while colliding together`) | `adv` |
| `#441` | 955 | `점점` | `[noun]` (`gradually, bit by bit`) | `adv` |

*(Entries tagged `noun` for Hangul jamo names [`#136 와`, `#392 에`] match their `S0.gloss` phrasing and are counted under Category 1 only per the POS rubric.)*

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 14 / 500)

There are `0` orphaned `inflections`, `0` links to zero-sense lemmas, `0` self-loops, and `0` missing `form-of` targets in the sample. However, **14 surface forms** (`11.4%` of the `123` `INFL`-resolved sample entries) resolve via winning `inflections` row (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`) to a wrong or unrelated lemma:
- **Noun/pronoun/copula eojeols hijacked by unrelated verb adnominals (`11`):** Because noun/pronoun + particle rows are absent from `inflections`, high-frequency eojeols match rare or unrelated verbal conjugations (`그는 -> 글다`, `우리는 -> 우리다`, `나를 -> 나르다`, `그를 -> 그르다`, `너를 -> 너르다`, `길을 -> 긷다`, `물을 -> 묻다`, `집은 -> 집다`, `때는 -> 때다`, `겁니다 -> 걸다`, `개는 -> 개다`).
- **Hanja `eumhun` gloss-reading hijacks (`2`):** `eumhun` rows on Hanja characters outrank `먹다` and `집다` in `rowid` order (`먹을 -> 喫` at `rowid=75` vs `먹다` at `76`; `집을 -> 扠` at `rowid=119` vs `집다` at `120`).
- **Missing irregular imperative (`1`):** `말다` lacks its irregular imperative `마라` in `inflections`, causing `#488 R1078 마라` (`"don't!"`) to resolve exclusively (`rowid=103828`) to `마다` (`"to smash"`).

| #Index | Corpus Rank | Surface (`INFL`) | Actual Winning `inflections` Row | Expected Resolution |
| --- | ---: | --- | --- | --- |
| `#005` | 5 | `그는` | `글다` (`determiner,formal,present`, `rowid=288492`: `contraction of 그을다`) | `그` + `-는` (`he, she [topic]`) |
| `#014` | 15 | `우리는` | `우리다` (`determiner,formal,present`, `rowid=238258`: `to soak out, extort`) | `우리` + `-는` (`we [topic]`) |
| `#067` | 92 | `나를` | `나르다` (`determiner,formal,future`, `rowid=23971`: `to carry`) | `나` + `-를` (`me [acc.]`) |
| `#078` | 105 | `그를` | `그르다` (`determiner,future,informal`, `rowid=17650`: `to be improper`) | `그` + `-를` (`him/her [acc.]`) |
| `#146` | 222 | `너를` | `너르다` (`determiner,future,informal`, `rowid=348208`: `to be wide`) | `너` + `-를` (`you [acc.]`) |
| `#226` | 393 | `먹을` | `喫` (`eumhun`, `rowid=75`: `[character] hanja form of 끽`) ahead of `먹다` (`76`) | `먹다` (`to eat`) |
| `#245` | 431 | `길을` | `긷다` (`determiner,formal,future`, `rowid=140562`: `to draw water`) | `길` + `-을` (`road/way [acc.]`) |
| `#305` | 578 | `물을` | `묻다` (`determiner,formal,future`, `rowid=27661`: `to ask; to inquire`) | `물` + `-을` (`water [acc.]`) |
| `#307` | 581 | `집을` | `扠` (`eumhun`, `rowid=119`: `[character] to pick up...`) ahead of `집다` (`120`) | `집` + `-을` (`house [acc.]`) / `집다` |
| `#382` | 782 | `집은` | `집다` (`determiner,formal,past`, `rowid=28797`: `to pick up`) | `집` + `-은` (`house [topic]`) |
| `#385` | 794 | `때는` | `때다` (`determiner,formal,present`, `rowid=230319`: `to light a fire`) | `때` + `-는` (`time [topic]`) |
| `#387` | 798 | `겁니다` | `걸다` (`formal,indicative,non-past,polite`, `rowid=2913`: `to hang`) | `것` + `입니다` (`will / it is...`) |
| `#413` | 872 | `개는` | `개다` (`determiner,formal,present`, `rowid=17116`: `to clear up`) | `개` + `-는` (`dog [topic]`) |
| `#488` | 1078 | `마라` | `마다` (`formal,imperative`, `rowid=103828`: `to smash`) — sole row | `말다` (`to not do / don't!`) |

*(Non-blocking base-lemma noise: Several `EXACT`-matched headwords also carry incoming `inflections` rows masked at lookup time—e.g., `#025 저는 -> 절다`, `#059 우린 -> 우리다`, `#091 가지고 -> 가지다`, `#092 위해 -> 위하다`, `#153 안다 -> 알다`, `#178 가요 -> 가다`, `#212 좋아요 -> 좋다`, `#228 가야 -> 가다`, `#232 가자 -> 가다`, `#257 하면 -> 하다`, `#325 해서 -> 하다`, `#329 아니 -> 알다`, `#348 사고 -> 사다`, `#395 사실 -> 사다/살다`, `#406 남자 -> 남다`, `#409 노래 -> 노랗다`, `#448 이름 -> 이르다`—and `#050 게` `S0` cites `거이`, which resolves to `"dialectal form of crab"` alongside valid `"nominative of 거"`.)*

---

### 4. Junk Entries (`junk_entry`: 1 / 500)

One sampled entry is a pure boilerplate-stub record:
- **`#177 R279 는`**: All three senses (`S0:[suffix] See the entry at -는- (-neun-, present tense-marking verb-internal suffix).`, `S1:[suffix] See the entry at -는...`, `S2:[particle] See the entry at -는...`) are uninformative cross-reference stubs with zero English definitions.

All other `499` sampled entries are genuine Korean words, inflections, Hanja character entries, or proper names with English definitions and zero foreign-language leaks or garbage IPAs.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. Direct codepoint inspection across all `500` entries (`entries.word`, `entries.ipa`, `entries.etymology`, `senses`, `inflections`, `related_forms`) confirms `100%` precomposed NFC Hangul/Hanja keys, zero `U+FFFD` replacement characters, zero mojibake, zero HTML entities/tags, zero wiki markup, zero PUA/IDC characters, and zero `U+202C` bidi controls.
- **`#241 물` (`entries.etymology`) verification:** The sole control-character flag in the sample is a pair of `U+2060` (`WORD JOINER`) characters wrapping `/⁠muke⁠/` inside `"Jurchen 木克 (mu-ke /\u2060muke\u2060/)"`, emitted by Wiktionary's Lua phonological slash template. Consistent with the cross-language benchmark (`ar`, `hu`, `la`), paired `/⁠...⁠/` `U+2060` wrappers in `entries.etymology` are benign non-breaking formatting rather than corrupt text. (Middle Korean tone dots `〮` [`U+302E`] in `#241 물`'s etymology `믈〮` are likewise valid standard Unicode Hangul tone marks.)

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-ko.txt` (`5,000` Tatoeba Korean eojeol tokens).
- **Raw top-500 coverage:** **67.8%** (`339 / 500` resolved: `225` `EXACT` + `114` `INFL`; cutoff rank `R1117` for `500` distinct resolved entries).
- **Unresolved tokens (`161`):**
  - **Agglutinative / clitic / contracted forms (`159`):** `152` tokens (`R11 그녀는`, `R25 것을`, `R35 것이다`, `R46 집에`, `R118 제가`, `R180 보스턴에`, `R417 했는데`, etc.) immediately recover a lemma in `entries`/`inflections` when stripped by `ReaderApp`'s `ko.morphology` clitic/ending rules (though `R343 사미는` and `R418 케이트는` peel to homographs `사미` `"novice Buddhist monk"` and `케이트` `"a four/cater"`). Another `7` tokens—`R71 그걸`, `R72 이건`, `R91 그건`, `R189 될` (`되다`), `R205 이걸`, `R359 가본` (`가다` + `보다`), and `R360 있니` (`있다`)—are contractions/inflections of existing entries missed by both `inflections` and the runtime clitic table.
  - **Genuine missing lemmas (`2`):** Standalone unhyphenated particle tokens `R270 를` and `R450 라고`, which exist in `entries` only under hyphenated `-를` and `-라고`.
- **Estimates:** `raw_unresolved = 161`, `genuine_missing_estimate = 2`, `agglutinative_or_clitic_estimate = 159`.
- **Sample IPA sparsity:** Only `15 / 500` (`3.00%`) sampled entries lack `ipa` (`#001 나는`, `#025 저는`, `#035 너는`, `#059 우린`, `#064 건`, `#090 뭘`, `#115 해요`, `#135 가는`, `#177 는`, `#260 사는`, `#280 내게`, `#307 扠`, `#430 써`, `#440 이상한`, `#480 몰라요` — mostly inflected forms/contractions plus `扠`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking flags:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `51,632` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` `inflections` pointing to zero-sense entries, `0` self-loop `inflections`, and `0` `table-tags`/`inflection-template` rows.
- **Inflection tag anomalies (`359,407` rows):** `60` `error_unrecognized_form`/`form` rows (`2` `error-unrecognized-form` rows on `깨뜨리다 -> "causative"`, `"깨다"`, plus `58` bare `form` rows including conjugation-table header strings `"해라체"` and `"해체"`), `152` `canonical` rows (`"1489."`, `"—가"`, `"가—"`), `12,822` `hangeul` Hanja-mapping rows, and `13` `eumhun` rows (including top-500 traps `먹을 -> 喫` and `집을 -> 扠`).
- **DB-wide IPA sparsity:** `16,710 / 51,632` (`32.36%`) entries lack `ipa`.
- **Full-DB encoding scan (none defective in top 500):**
  - `entries.etymology:pua_or_idc`: `7` rows (`U+2FF0..U+2FF2` ideographic description characters on Hanja entries `今`, `侯`, `候`, `晦`, `段`, plus PUA glyphs on `고구려` [`U+EEDE`, `U+EDCF`] and `고깔` [`U+E9AA`]).
  - `entries.etymology:control_or_invisible`: `12` rows (all paired `U+2060` around `/⁠...⁠/` in `물`, `염통`, `巪`, and 9 rare CJK Extension A characters `㐈..㫇`).
  - `entries.etymology:wiki_markup`: `1` row (`證` ending with `|Historical readings\n}}`).
  - `senses.gloss:wiki_markup`: `1` row (`乾坤`: `the [[w:I_Ching_hexagram_01#Hexagram_1||||||| (qian)]]`).
- **Full-DB junk / extraction noise:**
  - `entries.non_target_script`: `322` rows (`cia`, `x`, `ok`, `pc방`, etc.); `entries.punct_or_digit_only`: `105` rows (Braille glyphs `⠁..⠵`, `18`, `82`, `~`, `-`).
  - `senses.boilerplate`: `58` rows (e.g., `하다: See -어하다...`, `#177 는`); `senses.stub_lt2`: `0` rows.
  - `related_forms`: `24` anomalous rows (`related_word = "1"` footnote artifacts on `#003 이`, `#032 어떻게`, `#109 어디`, etc., and `"6+1=110+001"` on `乾`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-ko.txt` and rank `senses` (`43` Cat 1 + `10` Cat 2 defects):**
   - Rank top-5,000 Korean lemmas/forms and reorder `senses` so core pronouns/adverbs/particles/classifiers (`내`, `우리`, `못`, `다`, `마`, `건`, `년`, `가`, `널`, `와`, `본`, `분`, `명`, `당장`, `대체`, `자`) precede rare Sino-Korean nouns, Hangul jamo names (`가`, `와`, `에`), board-game/archaic numerals (`걸`, `자`), and vulgar slang (`년`, `보지`).
   - Fix `pos = noun` contradictions on `#091 가지고`, `#344 딱`, and `#441 점점` (and `#053 다` `[suffix]`).
2. **Exclude `eumhun` from `inflections`, bridge shadowed inflections, and pre-index high-frequency eojeol/particle forms (`14` Cat 3 + clitic coverage):**
   - Filter out `type = 'eumhun'` (and `type = 'hangeul'` when non-Hanja forms or exact stems exist) during build/lookup so `먹을` and `집을` never resolve to `喫` or `扠`, and add `말다`'s irregular imperative `마라` (`마라 -> 말다`).
   - Add unhyphenated aliases or fallback senses for standalone top-500 particles (`는`, `을`, `에`, `의`, `를`, `라고`), inject verbal-inflection senses onto exact homograph traps (`거야`, `할`, `하지`, `위해`, `일이`, `좋아요`, `가야`, `가자`, `하면`, `나랑`, `먹지`, `개가`, `해도`, `해서`, `아이가`, `보지`, `가도`), and expand `ReaderApp`/`build-dictionary.ts` handling for common noun+particle eojeols (`그는`, `우리는`, `나를`, `그를`, `너를`, `길을`, `물을`, `집은`, `때는`, `겁니다`, `개는`) plus missing contractions/inflections (`그걸`, `이건`, `그건`, `이걸`, `될`, `있니`, `가본`).
3. **Clean boilerplate stubs and minor DB-wide extraction leaks:**
   - Replace bare `"See the entry at ..."` / `"Used other than figuratively..."` stubs (`#177 는`, `#053 다`, `#328 앞에서`) with real English glosses, and strip `證`/`乾坤` wiki markup, PUA/control characters (`U+2060`), `form = "해라체"/"해체"` header rows, and `related_forms` footnote digits (`"1"`).
