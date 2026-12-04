# Hindi (`hi`) Dictionary Quality Audit

- **Language:** Hindi (`hi`)
- **Release tag:** `dict-hi-2026-11-13`
- **SHA-256:** `2046dd54e91f717bd819415415e7b1cd2050c31b2ebf1a903c1a6da68e67cb05`
- **File size:** 23.02 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `36,098` entries · `64,468` senses · `83,031` inflections · `4,783` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-hi.txt` (cutoff rank `R506`; `494` `EXACT` + `0` `INFL` + `6` unresolved; `0` collapsed duplicates)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **33 / 500** | Distinct sampled entries with ≥1 defect (`6` overlap two categories) |
| **Sample defect rate** | **6.60%** (`6.6%`) | 95% Wilson CI: **[4.74%, 9.12%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **29 / 500** (`5.80%`) | Homograph nouns/loans/names/characters, missing verb/postp senses, false `misspelling`, missing target |
| 2. `wrong_pos` | **5 / 500** (`1.00%`) | `name` hijacks (`गया`, `दे`, `करे`) and `character` hijacks (`न`, `आ`) on top-500 words |
| 3. `broken_lemma_or_inflection_link` | **5 / 500** (`1.00%`) | Dangling `सब ही` (`सभी`) + wrong winning `inflections` lemmas (`जाए`, `गये`, `काफी`, `दिए`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, placeholder-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero corruption (`U+2060` in `#143 बस`, `#287 गांधी`, `#296 शहर` verified benign `/⁠...⁠/` wrappers) |
| **Top-500 raw coverage** | **98.8%** (`494 / 500`) | `494` exact hits, `0` inflection hits, `6` unresolved (`5` missing Hindi variants/forms + `1` `ऑफ`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `के` at `R1` through `#500` `कश्मीर` at `R506`) in `hi-top500.txt`, drawn from `scripts/coverage-corpus-hi.txt` (`4,777` Devanagari tokens from `wordfreq-hi`). Six tokens between `R1` and `R500` (`R61 वाले`, `R375 वालों`, `R381 जहां`, `R416 मै`, `R444 वहां`, `R500 ऑफ`) failed to resolve, and all `500` resolved tokens (`R1..R506`) matched distinct `entries.word` headwords via `EXACT` (`0` collapsed tokens).
- **Direct SQLite verification:** Every sampled entry was read line-by-line, and multi-sense entries, `form-of` targets, `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid`, `related_forms`, and raw hex codepoints in `entries.etymology` were queried read-only against `/tmp/lector-dict-audit/dbs/dictionary-hi.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`102` flagged):** Every flagged colon entry is a valid multi-row Wiktionary inflection header (`"inflection of <lemma>:"`) immediately expanded by grammatical sub-definitions at `S1+` whose target lemma exists with valid senses (`0` colon-header defects).
  - **`PROPER_NOUN_S0` (`10` flagged) & `ABBREV_S0` (`1` flagged):** Seven of the ten `PROPER_NOUN_S0` entries are genuine top-300 proper names (`#042 भारत`, `#142 दिल्ली`, `#186 कांग्रेस`, `#230 राम`, `#233 पाकिस्तान`, `#272 भगवान`, `#287 गांधी`), and `#300 भाजपा` (`initialism of भारतीय जनता पार्टी, BJP`, paired with `#454 बीजेपी`) is a standard national political initialism with an inline English gloss (`0` defects). Only `#024 गया`, `#090 दे`, and `#216 करे` are true proper-name hijacks of high-frequency verbs.
  - **`LETTER_OR_CHAR_S0` (`3` flagged):** `#047 न` and `#096 आ` are genuine `character` hijacks of top-100 Hindi words (`"not"`, `"come"`), whereas `#380 द` has no buried Hindi lexical meaning (reflecting `wordfreq-hi` Devanagari transliteration of English *"the"* in media titles alongside `R500 ऑफ`, plus initials) and is excluded (`0` defect on `#380 द`).
  - **Valid `nuqtaless` / `alternative` forms & close polysemy excluded:** Seven `nuqtaless form of X` entries (`#146 ज्यादा`, `#165 सिर्फ`, `#182 फिल्म`, `#187 खुद`, `#268 खिलाफ`, `#309 तरफ`, `#417 जिला`) and standard spelling/alternative forms (`#070 नही`, `#080 ना`, `#111 मे`, `#140 वाली`, `#236 हूं`, `#279 हिन्दू`, `#342 प्रधानमंत्री`, `#365 हिन्दी`, `#433 मां`, `#451 साहब`, `#457 हालांकि`, `#460 गांव`, `#479 मांग`) point to existing DB targets and were not penalized (except `#329 काफी`, whose sole `inflections` row points to `कॉफ़ी` `"coffee"` instead of `काफ़ी` `"enough"`, and `#446 माना`, falsely labeled `"misspelling of मानना"`). Likewise, legitimate polysemous/dual-POS headwords (`#011 भी`, `#012 एक`, `#013 तो`, `#034 क्या`, `#113 मोदी`, `#143 बस`, `#161 पता`, `#198 उत्तर`, `#265 पूर्व`, `#267 कल`, `#285 आम`, `#292 भर`, `#311 मंत्री`, `#314 जान`, `#323 मत`, `#326 आदि`, `#348 प्रति`, `#361 जहाँ`, `#393 भाग`, `#412 मगर`, `#420 बोल`, `#427 खान`, `#439 लाल`, `#447 यादव`, `#466 मार`, `#477 बदल`) were not over-penalized.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 29 / 500)

Zero entries have empty senses or empty glosses, and all `102` `DANGLING_COLON` headers expand cleanly at `S1+`. However, **29 entries** fail at `sort_order = 0` (`sensesRanked = false` preserves Wiktionary alphabetical POS/etymology order and omits key functional senses), breaking down into:
- **Rare/minor nouns, loanwords, or clippings ahead of core verbs/conjunctions/adjectives (`16`):** `#016 कर` (`hand; arm` before `करना`), `#039 दिया` (`light, lamp` before `देना`), `#058 होता` (`hotr` before `होना`), `#075 कहा` (`word, advice` before `कहना`), `#079 सकता` (`apoplexy` — omits `सकना` completely), `#082 अगर` (`agarwood` before `if`), `#104 दी` (`elder sister` before `देना`), `#150 जाती` (`alternative spelling of जाति` before `जाना`), `#189 बन` (`forest` before `बनना`), `#195 पूरी` (`puri` bread before `पूरा` `"full"`), `#208 मिल` (`mill` before `मिलना`), `#221 आया` (`ayah` nursemaid before `आना`), `#243 चल` (`moving; trembling` across `S0–S7` before `चलना`), `#264 दौरान` (`revolving, whirling` before `duration; during`), `#382 लग` (`regional/archaic postp` before `लगना`), `#429 नई` (`river` before `नया` `"new"`).
- **Proper-name (`name`) and letter (`character`) hijacks (`5`):** `#024 गया` (`Gaya` city before `जाना`), `#047 न` (`20th consonant` before `not`), `#090 दे` (`De` caste before `देना`), `#096 आ` (`2nd vowel` before `आना`), `#216 करे` (male name before `करना`).
- **Alphabetical POS / narrow grammatical ordering burying core rank-6..359 senses (`3`):** `#006 और` (`adj` `other, different` before `conj` `and`), `#077 समय` (`adv` participial note before `noun` `time`), `#336 हमेशा` (`adj` `eternal` before `adv` `always`).
- **Omitted primary senses, false `misspelling` stub, and dangling `form-of` target (`5`):** `#019 लिए` (omits postposition `"for"`), `#084 सभी` (dangling `सब ही` with no English gloss), `#139 बारे` (`बारा` `"time, turn"`, omits `"about, concerning"`), `#358 चला` (omits `चलना` `"went"`, lists only `चलाना`), `#446 माना` (`misspelling of मानना` on standard past participle `"accepted, considered"`).

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#006` | 6 | `और` | `[adj] other, different` (`S1` `more`; `S2 [conj] and`) | `[conj] and` |
| `#016` | 16 | `कर` | `[noun] hand; arm` (`S1` `tax`; `S2 [verb] inflection of करना`) | `[verb] inflection of करना` (`do`) |
| `#019` | 19 | `लिए` | `[verb] inflection of लेना` (`took`; omits postposition `for`) | `[postp] for` (alongside `लेना`) |
| `#024` | 24 | `गया` | `[name] Gaya (a city in Bihar, India)` (`S1 [verb] जाना`) | `[verb] m.sg. perfective of जाना` (`went`) |
| `#039` | 39 | `दिया` | `[noun] light, lamp` (`S1` `Diya`; `S2 [verb] देना`) | `[verb] m.sg. perfective of देना` (`gave`) |
| `#047` | 47 | `न` | `[character] the twentieth consonant of Hindi` (`S1 [particle] not`) | `[particle] not, do not` |
| `#058` | 58 | `होता` | `[noun] hotr` (Vedic priest; `S1 [verb] होना`) | `[verb] m.sg. habitual of होना` |
| `#075` | 76 | `कहा` | `[noun] word, advice` (`S1` `claim`; `S2 [verb] कहना`) | `[verb] m.sg. perfective of कहना` (`said`) |
| `#077` | 78 | `समय` | `[adv] at the time that, when (after ... ते)` (`S1 [noun] time`) | `[noun] time` |
| `#079` | 80 | `सकता` | `[noun] apoplexy` (`S1` `fainting fit`; omits `सकना`) | `[verb] m.sg. habitual of सकना` (`can`) |
| `#082` | 83 | `अगर` | `[noun] agarwood` (`S1 [conj] if`) | `[conj] if` |
| `#084` | 85 | `सभी` | `[adj] alternative form of सब ही (sab hī)` (missing target, no gloss) | `[det]/[pron] all, everyone` |
| `#090` | 91 | `दे` | `[name] De (a type of Bengali Kayastha caste...)` (`S3 [verb] देना`) | `[verb] stem/subj./imp. of देना` (`give`) |
| `#096` | 97 | `आ` | `[character] the second vowel of Hindi` (`S1 [verb] आना`) | `[verb] stem/imp. of आना` (`come`) |
| `#104` | 105 | `दी` | `[noun] elder sister` (`S1 [verb] देना`) | `[verb] f.sg. perfective of देना` (`gave`) |
| `#139` | 140 | `बारे` | `[noun] inflection of बारा` (`time, turn`; omits `about`) | `[postp]/[noun] about, concerning` |
| `#150` | 151 | `जाती` | `[adj] alternative spelling of जाति` (`S1 [verb] जाना`) | `[verb] f.sg. habitual of जाना` (`goes`) |
| `#189` | 190 | `बन` | `[noun] forest` (`S1 [verb] बनना`) | `[verb] stem/imp. of बनना` (`become`) |
| `#195` | 196 | `पूरी` | `[noun] puri, poori` (`bread`; `S1 [adj] पूरा`) | `[adj] f. of पूरा` (`full, complete`) |
| `#208` | 209 | `मिल` | `[noun] mill (manufacturing plant)` (`S1 [verb] मिलना`) | `[verb] stem/imp. of मिलना` (`meet`) |
| `#216` | 217 | `करे` | `[name] a male given name` (`S2 [verb] करना`) | `[verb] 2sg/3sg subjunctive of करना` (`do`) |
| `#221` | 222 | `आया` | `[noun] ayah: nurse maid, nurse` (`S1 [verb] आना`) | `[verb] m.sg. perfective of आना` (`came`) |
| `#243` | 244 | `चल` | `[adj] moving; trembling` (`S0–S7` adj/noun; `S8 [verb] चलना`) | `[verb] stem/imp. of चलना` (`go, move`) |
| `#264` | 265 | `दौरान` | `[noun] revolving, turning, whirling` (`S1` `duration`, `S3` `while`) | `[noun]/[adv] duration, period; during` |
| `#336` | 337 | `हमेशा` | `[adj] eternal` (`S1 [adv] always`) | `[adv] always` |
| `#358` | 359 | `चला` | `[verb] inflection of चलाना` (`drive!`; omits `चलना` `"went"`) | `[verb] m.sg. perfective of चलना` (`went`) |
| `#382` | 385 | `लग` | `[postp] up to, as far as, until` (`S0–S3`; `S4 [verb] लगना`) | `[verb] stem/imp. of लगना` (`seem, feel`) |
| `#429` | 433 | `नई` | `[noun] river` (`S1 [adj] inflection of नया` `"new"`) | `[adj] f. of नया` (`new`) |
| `#446` | 451 | `माना` | `[verb] misspelling of मानना (mānnā)` (false `misspelling` stub) | `[verb] m.sg. pfv. of मानना` (`accepted`) |

*(Downstream impact: Because `#047 न` opens with `[character] the twentieth consonant of Hindi`, the `form-of` lemma preview for `#080 ना` displays `[character] the twentieth consonant of Hindi` in diagnostics. Note also that `ReaderApp`'s `parseFormOfGloss` lacks `'nuqtaless'` in `GRAMMATICAL_TAG_WORDS`, so all `8` `nuqtaless form of X` entries in the top 500 — `#146 ज्यादा`, `#165 सिर्फ`, `#182 फिल्म`, `#187 खुद`, `#268 खिलाफ`, `#309 तरफ`, `#329 काफी`, `#417 जिला` — require runtime expansion support to display the underlying nukta-lemma English glosses.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 5 / 500)

Five sampled entries violate rule `(c)` of the strict POS rubric (`0` NULL/empty/invalid POS rows DB-wide, and `0` direct POS/gloss contradictions):
- **Proper-name `name` hijacks on top-500 verbs (`3`):** `#024 गया` (`Gaya` city ahead of `जाना`), `#090 दे` (`De` caste ahead of `देना`), and `#216 करे` (male given name ahead of `करना`).
- **Alphabet `character` hijacks on top-100 function/content words (`2`):** `#047 न` (`consonant` ahead of negation particle `"not"`) and `#096 आ` (`vowel` ahead of `आना` `"come"`).

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#024` | 24 | `गया` | `[name]` (`Gaya (a city in Bihar, India)`) | `verb` |
| `#047` | 47 | `न` | `[character]` (`the twentieth consonant of Hindi`) | `particle` |
| `#090` | 91 | `दे` | `[name]` (`De (a type of Bengali Kayastha caste in eastern India)`) | `verb` |
| `#096` | 97 | `आ` | `[character]` (`the second vowel of Hindi`) | `verb` |
| `#216` | 217 | `करे` | `[name]` (`a male given name`) | `verb` |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 5 / 500)

DB-wide referential integrity has `0` orphaned `inflections`, `0` zero-sense targets, and `0` self-loops. Within the 500 sampled entries, **5 entries** exhibit broken `form-of` or winning `inflections` links (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`):
- **Dangling `form-of` target (`1`):** `#084 सभी` (`S0:[adj] alternative form of सब ही (sab hī)`) points to `"सब ही"`, which is absent from both `entries` and `inflections`, and `सभी` has `0` `inflections` rows.
- **Wrong winning `inflections` lemmas (`4`):**
  - `#193 जाए`, `#308 गये`, and `#332 दिए` omit direct `inflections` rows to `जाना`/`देना`, causing `WIN_INFL` (`rowid 1`) to resolve to unrelated homographs (`जाया` `[adj] born`, `गया` `[name] Gaya city`, and `दिया` `[noun] light, lamp`) ahead of their `alternative` variants (`जाये`, `गए`, `दिये`). Because all three entries contain only `form-of` senses (`!hasSubstantive`), `ReaderApp` (`entry.ts` lines 956–1004) also pulls these spurious homograph senses into the expanded entry.
  - `#329 काफी` (`nuqtaless form of काफ़ी`) has only one `inflections` row (`rowid=18093`), linking `काफी -> कॉफ़ी` (`[noun] coffee`) instead of `काफ़ी` (`[adj] enough, sufficient`, `[adv] quite`).

| #Index | Corpus Rank | Word | Actual Link / Target | Expected Target Lemma |
| --- | ---: | --- | --- | --- |
| `#084` | 85 | `सभी` | `S0`: `alternative form of सब ही` (`सब ही` missing; `0` `inflections` rows) | `सब` (`[det] all`) or standalone gloss |
| `#193` | 194 | `जाए` | `WIN_INFL` (`rowid=7404`): `जाया` (`[adj] born`) ahead of `जाये` (no `जाना` row) | `जाना` (`[verb] to go`) |
| `#308` | 309 | `गये` | `WIN_INFL` (`rowid=16984`): `गया` (`[name] Gaya city`) ahead of `गए` (no `जाना` row) | `जाना` (`[verb] to go`) |
| `#329` | 330 | `काफी` | Sole `INFL` (`rowid=18093`): `कॉफ़ी` (`[noun] coffee`) | `काफ़ी` (`[adj] enough; [adv] quite`) |
| `#332` | 333 | `दिए` | `WIN_INFL` (`rowid=1509`): `दिया` (`[noun] light, lamp`) ahead of `दिये` (no `देना` row) | `देना` (`[verb] to give`) |

*(Non-blocking `inflections` noise on other `EXACT` entries: `#004 की` ranks `करना` (`rowid=135`, secondary valid verb `"did"`) ahead of `का` (`rowid=136`, primary genitive postposition) because `entries.rank` is `NULL`; `#019 लिए`, `#307 किए`, `#346 आए`, `#461 जाएगी` link only to their valid `य`-spelling `alternative` entries rather than directly to `लेना`/`करना`/`आना`/`जाना`; `#138 तुम` and `#310 तू` carry inverted `direct` rows pointing to `तुमने`/`तूने`; and substantive base words carry masked homograph/cross-table `inflections` rows such as `#005 से -> सा`, `#017 ही -> हिया`, `#168 दोनों -> दोना`, `#202 पानी -> पाना`, `#224 सामने -> सामना`, `#298 जनता -> जनना`, `#325 हे -> हा`, `#481 संख्या -> अपरिमेय संख्या`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` across the 500 sampled entries. Every sampled token is a legitimate Hindi word, inflection, standard orthographic variant, proper name, national party initialism, or corpus-transliterated letter (`#380 द`). Sample IPA coverage is **`94.60%` (`473 / 500`)**: `27` sampled entries lack `ipa` (`#007 को`, `#035 अब`, `#070 नही`, `#098 इसके`, `#100 उसके`, `#158 वाला`, `#185 उसकी`, `#194 पार्टी`, `#197 अलग`, `#206 बड़ी`, `#229 यहां`, `#247 इतना`, `#261 अनुसार`, `#342 प्रधानमंत्री`, `#353 सारे`, `#366 अच्छे`, `#375 अच्छी`, `#379 जिसके`, `#388 विभाग`, `#389 सरकारी`, `#390 नीचे`, `#391 पीछे`, `#446 माना`, `#451 साहब`, `#453 नए`, `#457 हालांकि`, `#471 सारी`).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. Direct SQLite/hex inspection confirms **zero `U+FFFD` replacement characters**, zero mojibake, zero HTML entities/tags, zero raw wiki markup, zero `ZWNJ`/`ZWJ`, zero unpaired bidi controls (`U+202A`–`U+202E`, `U+2066`–`U+2069`), and 100% NFC Devanagari keys across all `500` sampled entries (`entries.word`, `entries.ipa`, `senses`, `inflections`, and `related_forms`).
- **Verified benign `entries.etymology` `U+2060` (`WORD JOINER`) hits (`3`):** Byte-level `hex(etymology)` inspection of the 3 automated `control_or_invisible` hits confirms all three contain solely **paired `U+2060` characters (`E2 81 A0`) wrapping slash phonological transcriptions `/⁠...⁠/`** emitted by Wiktionary's Lua formatting templates (zero `U+202C` or text corruption):
  - `#143 बस`: `Middle Persian ws (/⁠was⁠/)` (`2F E281A0 776173 E281A0 2F`).
  - `#287 गांधी`: `Middle Hindi گاندھی (gandhy /⁠gāndhī⁠/)` (`2F E281A0 67C4816E6468C4AB E281A0 2F`).
  - `#296 शहर`: `Middle Persian 𐭱𐭲𐭥𐭩 (štʿy /⁠šahr⁠/)` and `Parthian 𐭇𐭔𐭕𐭓 (ḥštr /⁠xšahr⁠/)` (also note unspaced `{{etymon}}` tree boundaries `*tk-e-trómder.?` and `(šahr)bor.`).

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-hi.txt` (`4,777` Devanagari tokens from `wordfreq-hi`).
- **Raw top-500 coverage:** **98.8%** (`494 / 500` exact headword hits across `R1..R500`; `0` `INFL` hits; `6` unresolved; cutoff rank `R506` for `500` distinct entries with `0` collapsed duplicates).
- **Unresolved tokens (`6`):**
  - **Missing inflections of `वाला` / `-वाला` (`2`):** `R61 वाले` and `R375 वालों`. Wiktionary stores `-वाले` only with a leading hyphen (`-वाले -> -वाला`), leaving standalone `वाले` and `वालों` absent from both `entries` and `inflections` (`hindiHooks.resolveStem` in `ReaderApp/api/src/lib/lookup/lang/hi.ts` neither strips `-े -> -ा` for `वाले` nor maps `वालों -> वाल` onto `वाला`).
  - **Missing anusvara / unnasalized orthographic variants (`3`):** `R381 जहां` (`जहाँ` at `#361`), `R416 मै` (`मैं` at `#060`), and `R444 वहां` (`वहाँ` exists in `entries`). Unlike `यहां`, `हूं`, `मां`, `गांव`, and `हालांकि` (all present in `entries`), these three unnasalized/anusvara forms lack entries/aliases.
  - **Devanagari English-title loanword (`1`):** `R500 ऑफ` (*"of"*, used in Indian news/institution titles such as *Times of India* / *State Bank of India*, parallel to `#380 द` *"the"*).

---

## Full-DB Structural & Encoding Health

Across all `36,098` entries, `64,468` senses, `83,031` inflections, and `4,783` related forms in `dictionary-hi.db`:

| Check | Count | Notes |
| --- | ---: | --- |
| `entries` with `rank IS NOT NULL` | `0` | Unranked DB (`ORDER BY i.rowid` on `inflections` tie-breaks) |
| Zero-sense entries / empty gloss / `NULL` POS | `0` / `0` / `0` | Clean relational integrity |
| Orphaned / zero-sense-target / `self_loop` / `table-tags` `inflections` | `0` / `0` / `0` / `0` | Clean target integrity DB-wide |
| `error-unrecognized-form` / `form` / `canonical` / `alternative` / `Urdu` `inflections` | `51` / `29` / `3` / `4,171` / `9,551` | `80` `error-*` + bare `form` rows (e.g. `किससे`, `तुमसे`, `मुझसे`, `#118 सबसे -> सब`) |
| `entries` missing `ipa` (`NULL` or empty) | `2,123` (`5.88%`) | `94.12%` DB-wide pronunciation coverage (`94.60%` in sample) |
| `entries.etymology:control_or_invisible` | `184` | `183` `U+2060` (`/⁠...⁠/` wrappers) + `1` `U+00AD` soft hyphen (`चपरास`: `but­ton`) |
| `senses.gloss:wiki_markup` (outside top 500) | `2` | `वास्तव` (`[essential]]`) and `स्वेतलाना` (`(Svetlána)}}`) |
| `entries.non_target_script` / `punct_or_digit_only` | `16` / `4` | Combining placeholders `◌ं`/`◌ँ`, `अश'आर`/`ए'तिराफ़`, 12 proverbs/templates (`...`/`?`/`;`); `“ ”`, `‘ ’`, `१०८`, `१०२` |
| `senses.boilerplate` / `senses.stub_lt2` / `related_forms` junk | `1`+`9` / `2` / `0` | `डलवाना` (`see डालना for more`) + 9 `"Used other than figuratively..."` idioms; `ऐ: "O"`, `अपुन: "I"` valid |

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-hi.txt` and rank `senses` (resolves all 29 Category 1, 5 Category 2, and 3 of 5 Category 3 defects):**
   - Rank top-5,000 Hindi words in `entries.rank` so `selectInflectionLemma` prioritizes `का` over `करना` (`#004 की`), `जाना` over `गया`/`जाया`, and `देना` over `दिया`.
   - Reorder merged `senses` to demote `character` (`#047 न`, `#096 आ`), `name` (`#024 गया`, `#090 दे`, `#216 करे`), rare Sanskrit/Perso-Arabic/loan nouns and clippings (`कर`, `दिया`, `होता`, `कहा`, `सकता`, `अगर`, `दी`, `जाती`, `बन`, `पूरी`, `मिल`, `आया`, `चल`, `दौरान`, `लग`, `नई`), and alphabetical POS inversions (`#006 और`, `#077 समय`, `#336 हमेशा`) below dominant modern senses.
   - Add direct verb senses to `#079 सकता` (`सकना`) and `#358 चला` (`चलना`), add `[postp] for` to `#019 लिए` and `"about, concerning"` to `#139 बारे`, replace `#446 माना`'s false `"misspelling of मानना"` with `"masculine singular perfective of मानना"`, and fix `#084 सभी` (`सब` instead of missing `"सब ही"`).
2. **Repair broken `inflections` links, missing top-500 forms, and `ReaderApp` `nuqtaless` expansion:**
   - Emit direct `inflections` rows for `जाए -> जाना`, `गये -> जाना`, `दिए -> देना`, `लिए -> लेना`, `किए -> करना`, `आए -> आना`, and `काफी -> काफ़ी` (ahead of `कॉफ़ी`), and remove inverted `direct` rows (`तुम -> तुमने`, `तू -> तूने`).
   - Add standalone entries/aliases for `वाले` (`R61`) and `वालों` (`R375`) alongside `-वाले`, add anusvara/unnasalized aliases `जहां -> जहाँ` (`R381`), `वहां -> वहाँ` (`R444`), `मै -> मैं` (`R416`), and add `ऑफ` (`R500`); in `ReaderApp/api/src/lib/lookup/entry.ts`, add `'nuqtaless'` to `GRAMMATICAL_TAG_WORDS` so all `8` nuqtaless top-500 entries expand cleanly.
3. **Clean minor DB-wide extraction artifacts in `scripts/build-dictionary.ts`:**
   - Strip stray `]]`/`}}` in `वास्तव` and `स्वेतलाना`, strip `U+00AD` (`चपरास`) and `U+2060` (`183` rows) in `entries.etymology`, normalize unspaced `{{etymon}}` `der.`/`bor.` boundaries, and filter punctuation/template entries (`◌ं`, `◌ँ`, `“ ”`, `‘ ’`, `१०२`, `१०८`, `मैं ... साल का हूँ`).
