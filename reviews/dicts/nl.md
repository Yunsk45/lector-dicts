# Dutch (`nl`) Dictionary Quality Audit

- **Language:** Dutch (`nl`)
- **Release tag:** `dict-nl-2026-11-13`
- **SHA-256:** `0f12f14cdd9c2ce669e03505da57de5f98220b560424029163ed53dbe40fd9a2`
- **File size:** `43.76 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Dutch.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `137,749` entries · `209,821` senses · `169,658` inflections · `45,303` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-nl.txt` (cutoff rank `R501`: `499` `EXACT` hits + `1` `INFL` hit `#471 twitter -> twitteren`, skipping unresolved `R156 the`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **27 / 500** | Distinct sampled entries with ≥1 defect (`#041`, `#108`, `#435` span 2 categories) |
| **Defect rate** | **5.40%** (`5.4%`) | 95% Wilson CI: **[3.74%, 7.74%]** (`z = 1.96`, `n = 500`) |
| `wrong_or_missing_first_sense` | **17 / 500** (`3.40%`) | Archaic/rare homographs, Belgian toponym (`komen`), self-folded stub (`uw`), buried `zeer`/`der`/`gemaakt` |
| `wrong_pos` | **1 / 500** (`0.20%`) | Non-lexical `name` (`Comines`) hijacking core verb `#108 komen` |
| `broken_lemma_or_inflection_link` | **12 / 500** (`2.40%`) | Unranked `rowid` inflection wins (`kan`, `komt`, `kwam`, `kom`, `geleden`, `maanden`, `ouders`), missing `welk` (`welke`), semicolon/missing form-of fallbacks (`hun`, `onze`, `minder`, `best`) |
| `junk_entry` | **0 / 500** (`0.00%`) | `0 issues found` in sample (`0` non-word artifacts, foreign leaks, or garbage IPA) |
| `encoding_problem` | **0 / 500** (`0.00%`) | `0 issues found` in sample (`0` U+FFFD, mojibake, raw markup, HTML, invisible chars, or non-NFC keys) |
| **Top-500 raw coverage** | **99.8%** (`499 / 500`) | `498` exact hits + `1` inflection hit (`twitter -> twitteren`), `1` unresolved (`R156 the`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `de` at `R1` through `#500` `voordat` at `R501`) of `/tmp/lector-dict-audit/bundles/nl-top500.txt`, drawn from `scripts/coverage-corpus-nl.txt` (`4,963` tokens from `wordfreq-nl`). Skipping the single unresolved English token (`R156 the`) yields `499` exact matches and `1` inflection match (`#471 R472 INFL(twitter) twitteren`).
- **Direct DB & runtime verification:** Every line `#001`–`#500` was read manually, and all multi-POS entries, `form-of` targets, outgoing `inflections` rows (ordered by `(e.rank IS NULL), e.rank, i.rowid`), `etymology`, `ipa`, and `related_forms` were inspected directly via read-only `sqlite3` / `bun:sqlite` queries on `dictionary-nl.db` and tested against `ReaderApp`'s `buildEntry` / `parseFormOfGloss` pipeline.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`DANGLING_COLON` (`60` flagged):** All `60` entries (e.g., `#050 wordt`, `#051 heb`, `#055 ben`, `#060 moet`, `#069 gaat`, `#075 andere`, `#086 nieuwe`) use standard Wiktionary multi-row `"inflection of <lemma>:"` headers immediately followed by `S1+` grammatical tag rows and are **not** colon defects (`#093 komt` and `#269 welke` are defective solely due to broken `inflections` links, not their colon headers).
  - **`FORM_OF_MISSING_TARGET` (`2` flagged):** `#193 zullen` (`targetKey="a verb"`) is a regex false positive inside `"used to form the future tense of a verb, together with an infinitive"` and is valid. Conversely, `#084 hun` (`S0="dative case of the third-person plural personal pronoun: them, to them"`) genuinely lacks target `"the third-person plural personal pronoun"` in `entries`, forcing `ReaderApp` at runtime to fall back to `selectFirstInflectionLemma("hun") -> het`!
  - **`PROPER_NOUN_S0` (`2` flagged):** `#172 nederland` (`[name] Netherlands`) is a genuine proper noun (`#326 amsterdam`, `#474 facebook`, `#493 europa` likewise), whereas `#108 komen` (`[name] Comines`) hijacks the core Dutch verb `komen` (`to come`).
  - **`LETTER_OR_CHAR_S0` (`10` flagged):** `#113 t`, `#180 m`, `#218 s`, `#226 a`, `#335 n`, `#361 e`, `#369 d`, `#441 i`, `#472 b`, `#473 c` arise from `wordfreq` apostrophe-stripping of Dutch clitics (`'t`, `'m`, `'s`, `'n`, all of which exist as separate apostrophe-bearing entries in `dictionary-nl.db` with accurate definitions) or abbreviations/hyphenations/numerals (`e-mail`, `b.v.`, `a.u.b.`, `2e`, Roman numerals). None of those `10` keys is a standalone Dutch word, so `[character]` is accurate and **not** counted as a defect (whereas standalone single-letter Dutch words `#049 u` and `#425 o` accurately lead with `[pron] you (polite)` and `[intj] oh`).
  - **`ABBREV_S0` (`1` flagged):** `#498 tv` (`[noun] abbreviation of televisie`) resolves cleanly to `televisie` (`[noun] television`) and is valid.
- **Unflagged POS-order polysemy:** Several high-frequency words open with a genuine, everyday modern Dutch sense in an earlier Wiktionary section/POS ahead of a higher-frequency grammatical or verbal sense: `#008 op` (`[adv] up` before `[prep] on`), `#013 te` (`[adv] too` before `[prep] to`), `#020 maar` (`[adv] only` before `[conj] but`), `#037 over` (`[adv] over` before `[prep]`), `#042 meer` (`[noun] lake` before `[det] more`), `#071 wil` (`[noun] will` before `willen`), `#082 onder` (`[adv]` before `[prep]`), `#102 staat` (`[noun] state` before `staan`), `#126 net` (`[noun] net` before `[adv] just`), `#229 kom` (`[noun] bowl` before `komen` — flagged under Category 3 only for `kom -> kommen`), `#235 kijk` (`[noun] view, opinion` before `kijken`), `#307 den` (`[noun] pine` before archaic `[article]`), `#314 zoek` (`[adj] lost, missing` before `zoeken`), `#400 hoor` (`[intj]` particle before `horen`), `#406 vroeg` (`[adj] early` before `vragen` past), `#438 weken` (`[verb] to soften/soak` before `week` plural), `#459 wilde` (`[adj] wild` before `willen` past), `#487 reden` (`[noun] reason` before `rijden` past). Because their `S0` meanings are standard living Dutch, they are excluded from defect counts and noted for future sense ranking.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 17 / 500)

Seventeen entries place an archaic, obsolete, rare, colloquial, or secondary homograph sense—or a Belgian place name (`komen`) or case-folded self-stub (`uw`)—at `sort_order = 0` ahead of the dominant modern Dutch meaning. Zero entries in the sample (or full DB) have `0` senses or empty glosses.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#041` | `41` | `kan` | `[noun] jug` (`S1` pot, `S2` can, `S3` khan; `kunnen` at `S4–S7`) | `[verb]` 1/2/3sg present of `kunnen` (`can, is able to`) |
| `#108` | `108` | `komen` | `[name] Comines (a city in Belgium)` (`to come` at `S1–S4`) | `[verb]` `to come` |
| `#114` | `114` | `waren` | `[verb] to wander, to roam` (`S1–S3` watch/protect/keep; `zijn` at `S4–S6`) | `[verb]` plural past indicative of `zijn` (`were`) |
| `#121` | `121` | `weet` | `[noun] awareness, knowledge` (`S1` science, `S2` notice; `weten` at `S3–S5`) | `[verb]` singular present indicative of `weten` (`know`) |
| `#149` | `149` | `uw` | `[det] alternative letter-case form of uw` (definition at `S1`) | `[det]` `your; second-person singular/plural possessive` |
| `#153` | `153` | `zit` | `[noun] the act of sitting` (`S1` exam term, `S2–S3` seat; `zitten` at `S4–S6`) | `[verb]` singular present indicative of `zitten` (`sit(s)`) |
| `#189` | `190` | `gemaakt` | `[adj] artificial, unnatural` (`S1` `fake, insincere`; `maken` at `S2`) | `[verb]` past participle of `maken` (`made`) |
| `#199` | `200` | `goede` | `[noun] good person` (`S1–S2` good guys / good; `goed` at `S3–S6`) | `[adj]` attributive inflection of `goed` (`good`) |
| `#296` | `297` | `dingen` | `[verb] to solicit` (`plural of ding` at `S1`) | `[noun]` plural of `ding` (`things`) |
| `#341` | `342` | `zeer` | `[adj] sore, painful` (`S1–S8` adj/noun `pain/grief/flaw`; `[adv]` at `S9`) | `[adv]` `very, to a high degree or intensity` |
| `#360` | `361` | `der` | `[adv] there` (colloquial variant of `daar`/`er`; `[article]` at `S1–S3`) | `[article]` genitive/dative of `de` (`of the`) |
| `#391` | `392` | `vond` | `[noun] synonym of vondst (“a find; the act of finding”)` (`vinden` at `S1`) | `[verb]` singular past indicative of `vinden` (`found`) |
| `#401` | `402` | `hou` | `[adj] friendly, of a favourable disposition` (`houden` at `S1–S4`) | `[verb]` 1/2sg present / imperative of `houden` (`hold, keep`) |
| `#435` | `436` | `ouders` | `[adj] synonym of bejaard (“elderly”)` (`plural of ouder` at `S1`) | `[noun]` plural of `ouder` (`parents`) |
| `#447` | `448` | `krijg` | `[noun] war` (archaic/literary; `krijgen` at `S1–S4`) | `[verb]` 1/2sg present / imperative of `krijgen` (`get, receive`) |
| `#470` | `471` | `stond` | `[noun] time; point in time, moment` (`S1–S2` age/hour; `staan` at `S3`) | `[verb]` singular past indicative of `staan` (`stood`) |
| `#482` | `483` | `geef` | `[noun] gift` (archaic standalone noun; `geven` at `S1–S4`) | `[verb]` 1/2sg present / imperative of `geven` (`give`) |

---

### 2. Wrong Part of Speech (`wrong_pos`: 1 / 500)

Zero entries have `NULL`, empty, or invalid POS tags, and zero entries have a POS tag directly contradicting `S0.gloss`. One top-500 core verb carries a non-lexical `S0.pos` (`name`) due to homograph hijack:

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#108` | `108` | `komen` | `[name] Comines (a city in Belgium)` | `verb` (`to come`) |

*(The remaining 16 Category 1 entries carry valid lexical POS tags matching their hijacking `S0` homograph glosses and are counted under Category 1 only.)*

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 12 / 500)

There are **0** orphaned `inflections` rows and **0** `inflections` links to zero-sense entries in the sample (and full DB). However, **12 top-500 entries** suffer from broken `inflections` or `form-of` lemma resolution—driven by (a) `entries.rank = NULL` across the entire DB causing `ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1` to pick obsolete/homograph lemmas, (b) `ReaderApp`'s `parseFormOfGloss()` failing on semicolon-annotated targets (`"... of weinig; less; fewer"`, `"... of goed; best"`), forcing runtime fallback to `selectFirstInflectionLemma()`, and (c) Wiktionary's `{{nl-personal pronouns}}` paradigm dump placing `het` (`[article]`) at `rowid 1` for Dutch pronouns:

| #Index | Corpus Rank | Word | Actual Winning `inflections` / Runtime Link | Expected Link |
| --- | --- | --- | --- | --- |
| `#041` | `41` | `kan` | `rowid=50 -> kun (alternative)` (`2sg present of kunnen`), ahead of `kunnen` (`rowid=51`) | `kunnen` (`to be able to`) |
| `#070` | `70` | `onze` | `rowid=2915 -> het` (`[article] neuter singular of de`), ahead of `ons` (`row 16`); `S2` (`... of ons; ours`) falls back to `het`, injecting `[pron (het)] it` at `S1` in `ReaderApp` | `ons` (`our` / `us`) |
| `#084` | `84` | `hun` | `S0` (`... of the third-person plural personal pronoun: them, to them`) misses target; `ReaderApp` falls back at runtime to `rowid=2530 -> het (error-unrecognized-form)` (`[article]` / `'it'`) | `zij` / `hun` (not `het`) |
| `#093` | `93` | `komt` | `rowid=10432 -> kommen` (`[noun] plural of kom`), ahead of `komen` (`rowid=10433`, `[name] Comines`) | `komen` (`to come`) |
| `#205` | `206` | `kwam` | `rowid=10430 -> kommen` (`[noun] plural of kom`), ahead of `komen` (`rowid=10431`, `[name] Comines`) | `komen` (`to come`) |
| `#229` | `230` | `kom` | `rowid=10428 -> kommen` (`[noun] plural of kom`), ahead of `komen` (`rowid=10429`, `[name] Comines`) | `komen` (`to come`) |
| `#269` | `270` | `welke` | Sole `inflections` row (`rowid=35460`) maps `welke -> welken (archaic,present,singular,subjunctive -> [verb] to wither)`; `welk` is absent from `inflections` (and `S4` `; which` pulls `welken` `'to which, to whom'` at runtime) | `welk` (`which, what`) |
| `#272` | `273` | `geleden` | `rowid=9621 -> gelid (plural)` (`[noun] row of a formation, battle line`), ahead of `lijden` (`rowid=9622`, `participle,past`) | `lijden` (`to suffer`) |
| `#291` | `292` | `minder` | `S0` (`comparative degree of weinig; less; fewer`) fails target lookup on `; less; fewer`; `ReaderApp` falls back to `rowid=10228 -> min ([prep] minus)` ahead of `weinig` (`rowid=10229`) | `weinig` (`little, few`) |
| `#351` | `352` | `best` | `S0` (`superlative degree of goed; best`) fails target lookup on `; best`; `ReaderApp` falls back to `rowid=6025 -> bes (alternative -> [noun] berry)` ahead of `goed` (`rowid=6026`) | `goed` (`good`) |
| `#403` | `404` | `maanden` | `rowid=12577 -> manen (past,plural)` (`[verb] to urge, admonish`), ahead of `maand` (`rowid=12578`, `plural -> [noun] a month`) | `maand` (`a month`) |
| `#435` | `436` | `ouders` | `rowid=15428 -> oud (comparative,partitive)` ahead of `ouder` (`rowid=15429`, `plural -> [noun] parent`); `S0` (`synonym of bejaard`) also overrides `ouder` in `ReaderApp` | `ouder` (`parent`) |

*(Note: Because `{{nl-personal pronouns}}` dumps all ~54 pronoun cells onto `het`, the 20 other personal/possessive/reflexive pronouns in the top 500—`ik`, `je`, `zijn`, `hij`, `ze`, `we`, `mijn`, `haar`, `me`, `ons`, `zich`, `mij`, `jij`, `wij`, `hem`, `jullie`, `uw`, `jou`, `jouw`, `hen`—also carry `het` at `rowid 1` in `inflections`, though exact headword matching masks it at runtime. Likewise, base lemmas `#300 maart -> maren`, `#304 school -> schuilen`, `#372 horen -> hoorn`, `#429 halen -> van halen`, `#355 moeder -> vader`, `#319 vier -> vuur`, `#137 steeds -> stads`, `#100 dag -> dagge`, `#074 doen -> toen`, and `#067 goed -> goed, met jou?` carry noisy incoming `inflections` rows masked by exact lookup.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled key is a legitimate Dutch word, proper name, abbreviation, or `wordfreq` letter artifact with valid English glosses and clean IPA (`466 / 500` have non-NULL IPA; `34` lack IPA).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are valid NFC UTF-8, and zero sampled rows across `entries`, `senses`, `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, or stray control/invisible characters.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw top-500 coverage:** **`99.8%`** (`499 / 500` resolved: `498` `EXACT` headword hits + `1` `INFL` hit).
- **Single `INFL` hit (`#471`, rank 472):** `twitter` -> `twitteren` (`first-person,present,singular` `[verb] to tweet`). Note that in `wordfreq-nl`, `twitter` primarily represents the proper noun `Twitter` (which lacks a `[name]` entry in `entries`, whereas `#474 facebook` has `[name] Facebook`).
- **Sole unresolved token (`1`):**
  - Rank `156`: `the` — English definite article leaking into `scripts/coverage-corpus-nl.txt` (web/subtitle corpus noise).
- **Estimated genuine missing Dutch words:** **`0 / 1`** (and `0 / 1` agglutinative/clitic misses; Dutch clitic contractions `'t`, `'m`, `'s`, `'n`, `'k`, `'r` are all present in `entries`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking flags:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `137,749` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty gloss senses, `0` `NULL`/empty POS senses, `0` orphaned `inflections` rows, `0` `inflections` pointing to zero-sense entries, `0` self-loop `inflections` rows, and `0` `table-tags`/`inflection-template` rows.
- **Inflection tag health:** `0` bare `form` rows; `23` `canonical` rows; `14` `error-unknown-tag` rows; and `924` `error-unrecognized-form` rows (`650` bare `error-unrecognized-form` from pronominal adverb cross-links like `waarin`/`daarom`, plus `274` compound pronoun-table tags across `het`/`ik`/`hij`/etc.). `{{nl-personal pronouns}}` generates `54` outgoing `inflections` rows from `het` alone, poisoning pronoun inflection lookups across the lexicon.
- **Full-DB encoding scan:**
  - `0` non-NFC `entries.word` keys, `0` `U+FFFD`, `0` HTML tags/entities, `0` `senses.stub_lt2` rows.
  - `entries.etymology:control_or_invisible`: `5` rows (`amber`, `samosa`, `wau`, `arsenicum`, `sesam`), all containing `U+2060` (`WORD JOINER`) from Wiktionary `{{etymon}}` trees (none in top 500).
  - `senses.gloss:wiki_markup`: `1` row (`theanine: [[]]theanine`, outside top 500).
- **Full-DB junk scan:** `13` `entries.punct_or_digit_only` entries (Braille patterns, `112`, quote marks `„ ”` / `‚ ’` tagged `punct`), `576` `entries.non_target_script` entries (mostly period-bearing abbreviations like `ft.`, `a.m.`, `mr.`, `dr.`, `ca.`, plus `b&b`), and `4` genuine `See ...` cross-reference stubs (`ge-: See ge- -te.`, `-te: See ge- -te.`, `kroonjuweel: See kroonjuwelen.`, `poeper: See met de poepers zitten.`, while the remaining 7 `senses.boilerplate` scanner hits are false positives on English `"see you..."` in `tot ziens` / `tot morgen` / `de mazzel`).

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-nl.txt`:** Ranking `entries` breaks `rowid` ties in `selectInflectionLemma` (`ORDER BY (e.rank IS NULL), e.rank, i.rowid`), immediately fixing `kan -> kunnen` (over `kun`), `komt`/`kwam`/`kom -> komen` (over `kommen`), `geleden -> lijden` (over `gelid`), `minder -> weinig` (over `min`), `best -> goed` (over `bes`), `maanden -> maand` (over `manen`), and `ouders -> ouder` (over `oud`).
2. **Exclude `{{nl-personal pronouns}}` and pronominal-adverb cross-dumps during `nl` build:** Filter out `het -> <54 personal pronouns>` (and reciprocal `ik`/`hij`/`zij`/`wij` pronoun-box rows) and pronominal-adverb `error-unrecognized-form` cross-links during `inflections` extraction, and ensure `welke -> welk` is indexed in `inflections`.
3. **Fix semicolon target parsing in `ReaderApp` (`parseFormOfGloss`):** In `api/src/lib/lookup/entry.ts`, split `;` alongside `,` / `:` / `(` when extracting `targetClean`, and handle descriptive targets like `"the third-person plural personal pronoun"` cleanly—preventing `#084 hun`, `#291 minder`, `#351 best`, `#070 onze`, and `#269 welke` from falling back to wrong `inflections` rows at runtime.
4. **Promote core modern Dutch senses / demote proper-noun and archaic homographs:** Rank `#108 komen` (`[verb] to come`) above Belgian toponym `Comines`, `#149 uw` substantive gloss above its circular letter-case cross-ref, and rank modern grammatical/verbal senses above archaic/rare homographs on `kan`, `waren`, `weet`, `zit`, `gemaakt`, `goede`, `dingen`, `zeer`, `der`, `vond`, `hou`, `ouders`, `krijg`, `stond`, and `geef`.
5. **Clean remaining minor build-time artifacts:** Strip `U+2060` (`WORD JOINER`) from the 5 `etymology` trees, remove the `[[]]` prefix in `theanine`, filter Braille/punctuation artifacts (`„ ”`, `‚ ’`), and consider adding common proper noun `[name]` `Twitter` alongside `Facebook`.
