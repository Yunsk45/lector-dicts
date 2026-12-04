# Spanish (`es`) Dictionary Quality Audit

- **Language:** Spanish (`es`)
- **Release Tag:** `dict-es-2026-11-13b`
- **File Size:** `274.38 MB`
- **SHA-256:** `698fc12acfc52b26b9f2403a258e9c9485c4781c00b7732c632e99bb07ee8900`
- **Source & Dump Date:** Wiktionary (English edition) via wiktextract / kaikki.org (`kaikki.org-dictionary-Spanish.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Database Scale:** `773,494` entries | `912,883` senses | `1,157,334` inflections | `43,725` related forms | `0` ranked entries

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| Sample Size | 500 | Top 500 distinct entries resolved from `scripts/coverage-corpus-es.txt` (ranks `1..502`) |
| Unique Defective Entries | **49 / 500** | Counted at most once per sampled entry across all 5 categories |
| Estimated Error Rate | **9.80%** (`9.8%`) | 95% Wilson CI: **[7.49%, 12.72%]** |
| 1. Wrong or Missing First Sense (`S0`) | **41** (`8.2%`) | Letter names, abbreviations, proper nouns, and obscure homographs beat primary words |
| 2. Wrong POS (`S0.pos`) | **8** (`1.6%`) | Non-lexical `character` (`y, a, o, e`) or `name` (`al, como, si, amor`) on core lexical words |
| 3. Broken Lemma or Inflection Link | **12** (`2.4%`) | Unranked `rowid` tie-breaking (`her` > `haber`, `e` > `ser`, `crear` > `creer`), demonstrative cross-links (`ese` ↔ `este`), `saber -> se` |
| 4. Junk Entry | **0** (`0.0%`) | No non-word artifacts, boilerplate-only stubs, or foreign leaks in top 500 |
| 5. Encoding Problem | **0** (`0.0%`) | Zero real corruptions in sample (`1` benign `U+2060` etymology wrapper on `español` noted below) |
| Top-500 Raw Corpus Direct-DB Coverage | **498 / 500 (99.6%)** | `498` exact hits, `0` inflection hits, `2` unresolved (`the`, `etc`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated the top 500 distinct Spanish dictionary entries (`#001`–`#500`) resolved from `scripts/coverage-corpus-es.txt` (`4,985` tokens from `wordfreq-es`). Because only two raw tokens in the top 500 failed direct lookup (`the` at R306 and `etc` at R458), the 500-entry sample reaches cutoff rank `R502`, with all 500 entries matching via `EXACT` key lookup.
- **Manual + DB Inspection:** Every entry `#001`–`#500` in `es-top500.txt` was reviewed line-by-line, and all ambiguous, multi-POS, or suspicious entries—plus all `inflections`, `etymology`, `ipa`, `related_forms`, and `form-of` targets—were verified directly against `/tmp/lector-dict-audit/dbs/dictionary-es.db` in read-only mode (`sqlite3 -readonly` / `bun:sqlite { readonly: true }`).
- **False-Positive Calibration:**
  - All 12 `DANGLING_COLON` flags (`#043 está`, `#113 sea`, `#178 debe`, `#206 da`, `#223 quiere`, `#260 gusta`, `#314 vas`, `#337 sigue`, `#348 sabe`, `#392 estás`, `#448 pueda`, plus `#237 podemos` which is defective for `podar` before `poder`) are multi-row Wiktionary `inflection of <lemma>:` headers followed immediately by grammatical tags at `S1+` and were **not** flagged as colon defects.
  - All 3 `FORM_OF_MISSING_TARGET` flags (`#019 lo` → `él` and `usted`; `#099 les` → `ellos` and `ellas`; `#202 bajo` → regex false hit on `"short (of little height)"`) resolve cleanly in the DB and were **not** flagged.
  - Single-letter corpus artifacts that are genuinely letters/abbreviations rather than standalone Spanish words (`#256 d`, `#315 c`, `#351 i`, `#395 s`, `#424 m`) and genuine proper nouns (`#227 méxico`, `#231 españa`, `#328 argentina`, `#352 madrid`, `#378 juan`, `#490 josé`, `#497 chile`) were **not** flagged. Similarly, valid high-frequency ambiguous verb forms (`#044 fue` / `#195 fueron` `ir` vs `ser`) and conversational `intj` markers whose gloss preserves the dominant meaning (`#253 vamos` `"let's go!"`, `#420 digo` `"I mean"`, `#463 sabes` `"you know?"`, `#496 buenas` `"hello"`) were **not** flagged.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`41 / 500`, `8.2%`)

Zero entries in the sample (or full DB) have `0` senses or empty glosses. However, **41 entries** in the top 500 have an inappropriate or hijacked primary sense at `sort_order = 0`. Because `dictionary-es.db` preserves raw Wiktionary etymology/POS ordering (`0` ranked entries), rare homographs, letter names, abbreviations, proper nouns, and specialized senses systematically precede the dominant modern Spanish meaning.

**Top 30 affected entries by corpus rank** (all 41 entries are recorded in `es-verdict.json`):

| #Index | Rank | Word | Actual `S0` in DB | Expected `S0` |
| --- | --- | --- | --- | --- |
| `#001` | R1 | `de` | `[noun] The name of the Latin script letter D/d.` (`prep` at `S1`) | `[prep] of; from` |
| `#006` | R6 | `y` | `[character] The twenty-sixth letter of the Spanish alphabet...` (`conj` at `S1`) | `[conj] and` |
| `#007` | R7 | `a` | `[character] The first letter of the Spanish alphabet...` (`prep` buried at `S3`) | `[prep] to, at` |
| `#009` | R9 | `no` | `[noun] abbreviation of noroeste; northwest` (`adv` at `S1`, `intj` at `S2`) | `[adv] not` / `[intj] no` |
| `#011` | R11 | `se` | `[noun] abbreviation of sudeste; southeast` (`pron` at `S1`) | `[pron] reflexive/passive/impersonal pronoun` |
| `#017` | R17 | `una` | `[noun] feminine of uno` (`uno` has no noun sense; `article` at `S1`) | `[article] feminine singular of un` (`a, an`) |
| `#021` | R21 | `al` | `[name] initialism of América Latina` (`contraction` at `S1`) | `[contraction] contraction of a + el` |
| `#022` | R22 | `como` | `[name] Como (a city and comune... Lombardy)` (+ 9 places; `adv`/`conj` at `S10..S18`) | `[adv]`/`[conj] how, as, like` |
| `#023` | R23 | `me` | `[noun] initialism of muerte encefálica (“brain death”)` (`pron` at `S1`) | `[pron] me, to me, myself` |
| `#025` | R25 | `si` | `[name] abbreviation of Sinaloa: a state of Mexico` (`conj` at `S1`) | `[conj] if, whether` |
| `#027` | R27 | `te` | `[noun] The name of the Latin script letter T/t.` (`pron` at `S1`) | `[pron] you, to you, yourself` |
| `#028` | R28 | `o` | `[character] The sixteenth letter of the Spanish alphabet...` (`conj` at `S2`) | `[conj] or` |
| `#040` | R40 | `son` | `[noun] tone (pleasant sound)` (`ser` 3pl buried at `S3`) | `[verb] third-person plural present indicative of ser` |
| `#060` | R60 | `puede` | `[intj] it's possible; could be` (`poder` at `S1..S3`) | `[verb] inflection of poder` (`can, is able to`) |
| `#083` | R83 | `e` | `[character] The fifth letter of the Spanish alphabet...` (`conj` at `S2`) | `[conj] and (before i-/hi-)` |
| `#084` | R84 | `ese` | `[noun] The name of the Latin script letter S/s.` (`det` at `S1`) | `[det] that` |
| `#120` | R120 | `creo` | `[verb] first-person singular present indicative of crear` (`creer` at `S1`) | `[verb] first-person singular present indicative of creer` |
| `#136` | R136 | `he` | `[adv] here is` (`S1` `behold`, `S2` Hebrew letter ה; `haber` at `S3`) | `[verb] inflection of haber` (`I have`) |
| `#172` | R172 | `nueva` | `[noun] news, novelty` (`adj` at `S1`) | `[adj] feminine singular of nuevo` (`new`) |
| `#174` | R174 | `primera` | `[noun] first gear (lowest gear in a motor vehicle)` (`adj` at `S2`) | `[adj] feminine singular of primero` (`first`) |
| `#175` | R175 | `veces` | `[prep] by, times (multiplication)` (`noun` `plural of vez` at `S1`) | `[noun] plural of vez` (`times, instances`) |
| `#201` | R201 | `partido` | `[adj] broken` (`S1` heraldic `per pale`; `noun` `party`, `game, match` at `S4..S5`) | `[noun] party` / `game, match` (or `participle` of `partir`) |
| `#205` | R205 | `sino` | `[noun] destiny, fate, lot` (`conj` at `S1`) | `[conj] but (rather); except` |
| `#211` | R211 | `buena` | `[noun] inheritance` (`adj` at `S1`) | `[adj] feminine singular of bueno` (`good`) |
| `#237` | R237 | `podemos` | `[verb] inflection of podar:` (`to prune`, outside top 5000; `poder` at `S3`) | `[verb] first-person plural present indicative of poder` |
| `#254` | R254 | `van` | `[noun] van (vehicle)` (`ir` 3pl at `S1`) | `[verb] third-person plural present indicative of ir` |
| `#264` | R264 | `pasa` | `[noun] raisin` (`pasar` at `S2..S4`) | `[verb] inflection of pasar` (`passes, happens`) |
| `#269` | R269 | `san` | `[noun] financial, temporal-savings scheme...` (`adj` `santo` at `S1`) | `[adj] apocopic form of santo` (`Saint`) |
| `#301` | R301 | `través` | `[noun] bend, turn` (sole sense; omits `a través [de]` / crosswise usage) | `[noun] across, through (in a través de); crosswise` |
| `#307` | R308 | `amor` | `[name] a surname` (`noun` `love` at `S1`) | `[noun] love` |

**Pattern Summary (including remaining 11 entries `#311`–`#485`):**
1. **Letter names & abbreviations hijacking top-100 function words (12):** `#001 de`, `#006 y`, `#007 a`, `#009 no`, `#011 se`, `#021 al`, `#023 me`, `#025 si`, `#027 te`, `#028 o`, `#083 e`, `#084 ese` (plus `#453 ve` at R454).
2. **Rare noun/adjective homographs burying core conjugated verbs/adverbs/adjectives (17):** `#040 son` (`tone` vs `ser`), `#172 nueva` (`news` vs `new`), `#174 primera` (`first gear` vs `first`), `#205 sino` (`fate` vs `but rather`), `#211 buena` (`inheritance` vs `good`), `#254 van` (`van vehicle` vs `ir`), `#264 pasa` (`raisin` vs `pasar`), `#269 san` (`savings scheme` vs `Saint`), `#311 incluso` (R312, `[adj] enclosed, included` vs `[adv] even, including`), `#330 hemos` (R331, `[noun] plural of hemo` vs `haber`), `#368 haya` (R369, `[noun] beech tree` vs `haber` subjunctive), `#414 trata` (R415, `[noun] trafficking` vs `tratar`), `#427 queda` (R428, `[noun] curfew` vs `quedar`), `#451 segunda` (R452, `[noun] second gear` vs `segundo`), `#485 deja` (R487, `[noun] rest (after cutting textiles)` vs `dejar`), plus `#017 una` (`[noun] feminine of uno` vs `article`) and `#175 veces` (`[prep] multiplication` vs `plural of vez`).
3. **Verb/verb alphabetical ties and narrow/archaic primary senses (8):** `#120 creo` (`crear` vs `creer`), `#237 podemos` (`podar` vs `poder`), `#452 siento` (R453, `[verb] sentar` `"to seat"` vs `sentir` `"to feel, I'm sorry"`), `#060 puede` (`[intj] it's possible` vs `poder`), `#136 he` (`[adv] here is` vs `haber`), `#201 partido` (`[adj] broken` vs `party`/`match`), `#386 sentido` (R387, `[adj] deeply felt` vs `[noun] sense, meaning`), `#426 policía` (R427, outdated `"Civility, polity, public order..."` ahead of `S1` `"police"`), and `#301 través` (`bend, turn` omitting `a través`).
4. **Proper nouns hijacking top content/function words (2):** `#022 como` (`Como, Lombardy`) and `#307 amor` (`a surname`).

---

### 2. Wrong POS (`8 / 500`, `1.6%`)

All 8 `wrong_pos` defects are caused by non-lexical Wiktionary POS tags (`character` or `name`) appearing at `sort_order = 0` on high-frequency function or content words due to homograph hijack:

| #Index | Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | --- | --- | --- | --- |
| `#006` | R6 | `y` | `[character]` The twenty-sixth letter of the Spanish alphabet... | `conj` (`and`) |
| `#007` | R7 | `a` | `[character]` The first letter of the Spanish alphabet... | `prep` (`to, at`) |
| `#021` | R21 | `al` | `[name]` initialism of América Latina | `contraction` (`a + el`) |
| `#022` | R22 | `como` | `[name]` Como (city in Lombardy) | `adv` / `conj` (`how, as, like`) |
| `#025` | R25 | `si` | `[name]` abbreviation of Sinaloa: a state of Mexico | `conj` (`if, whether`) |
| `#028` | R28 | `o` | `[character]` The sixteenth letter of the Spanish alphabet... | `conj` (`or`) |
| `#083` | R83 | `e` | `[character]` The fifth letter of the Spanish alphabet... | `conj` (`and`) |
| `#307` | R308 | `amor` | `[name]` a surname | `noun` (`love`) |

---

### 3. Broken Lemma or Inflection Link (`12 / 500`, `2.4%`)

While there are **0** orphaned inflections, **0** links to zero-sense entries, and **0** broken `form-of` targets in the top 500, **12 entries** have wrong winning `inflections` lemmas (sorted by `(e.rank IS NULL), e.rank, i.rowid` when `entries.rank` is `NULL` across the DB):

| #Index | Rank | Word | Actual Winning `INFL` (or Form-Of) Link | Expected Link |
| --- | --- | --- | --- | --- |
| `#013` | R13 | `es` | `es -> e (plural)` (`[character]` letter E), ahead of `ser` | `ser` (`to be`) |
| `#031` | R31 | `este` | `este -> ese (error-unrecognized-form,masculine,proximal,singular)` | Remove spurious `ese` cross-link |
| `#033` | R33 | `esta` | `esta -> ese (error-unrecognized-form,feminine,proximal,singular)`, ahead of `este` | `este` (`this`) |
| `#036` | R36 | `ha` | `ha -> her (first-person,present,singular,subjunctive)` (`alt. of hacer`), ahead of `haber` | `haber` (`to have`) |
| `#084` | R84 | `ese` | `ese -> este (error-unrecognized-form,masculine,medial,singular)` | Remove spurious `este` cross-link |
| `#085` | R85 | `han` | `han -> her (plural,present,subjunctive,third-person)` (`alt. of hacer`), ahead of `haber` | `haber` (`to have`) |
| `#120` | R120 | `creo` | `S0` and winning `INFL` both link `creo -> crear` (`to create`), ahead of `creer` | `creer` (`to believe, think`) |
| `#134` | R134 | `estos` | `estos -> ese (error-unrecognized-form,masculine,plural,proximal)`, ahead of `este` | `este` (`this`) |
| `#136` | R136 | `he` | `he -> her (indicative,present,singular,third-person)` (`alt. of hacer`), ahead of `haber` | `haber` (`to have`) |
| `#142` | R142 | `estas` | `estas -> ese (error-unrecognized-form,feminine,plural,proximal)`, ahead of `este` | `este` (`this`) |
| `#251` | R251 | `saber` | Sole row links `saber -> se (base-form)` (unique `base-form` row in DB) | Remove bogus `saber -> se` row |
| `#330` | R331 | `hemos` | `hemos -> her (first-person,indicative,plural,present)` (`alt. of hacer`), ahead of `haber` | `haber` (`to have`) |

Note: At runtime in ReaderApp, `exactStage` matches all 500 entries directly before `inflectionsStage`; however, `saber -> se (base-form)` and the `ese ↔ este` demonstrative `error-unrecognized-form` cross-links pollute the `inflections` index and any fallback/stem lookup (`findLemmaEntry`) that falls back to `selectInflectionLemma`.

---

### 4. Junk Entry (`0 / 500`, `0.0%`)

**0 issues found.** All 500 sampled entries represent valid Spanish dictionary headwords (or real Spanish alphabetic/abbreviation entries like `d`, `c`, `i`, `s`, `m`) with substantive glosses or valid inflected form-of definitions.

---

### 5. Encoding Problem (`0 / 500`, `0.0%`)

`0 issues found` in the 500 sampled entries. All 500 keys, IPAs, senses, and inflections are clean NFC UTF-8. *(One entry, `#407 español`, carries benign `U+2060` WORD JOINER slash-wrappers around `/⁠...⁠/` inside `entries.etymology`, noted under Full-DB Structural & Encoding Health below per cross-language calibration.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Direct-DB Coverage:** **498 / 500 (99.6%)** (`498` exact matches, `0` inflection-only matches, `0` fallback hits).
- **Unresolved Tokens (`2`):**
  1. **Rank 306 — `the`**: English function-word noise in `wordfreq-es` (not a genuine Spanish vocabulary gap).
  2. **Rank 458 — `etc`**: Genuine Spanish abbreviation (`etcétera`), unresolved on exact lookup only because `entries` stores `etc.` (with a trailing period) without a periodless `etc` entry/alias.
- **Assessment:** Genuine missing estimate in the raw top 500 is **1** (`etc`), with **0** agglutinative/enclitic misses in ranks 1–500 (enclitic verb forms such as *hacerlo*, *dímelo* appear below rank 500 and are handled dynamically by ReaderApp's Spanish enclitic hook).

---

## Full-DB Structural & Encoding Health

| Structural / Integrity Check | Full-DB Count | Concrete Samples & Notes |
| --- | ---: | --- |
| Total entries / senses / inflections | `773,494` / `912,883` / `1,157,334` | Plus `43,725` `related_forms`; `0` entries have `rank` populated |
| Zero-sense entries | `0` | Clean |
| Empty glosses / `NULL` POS senses | `0` / `0` | Clean |
| Orphaned inflections / to 0-sense lemma | `0` / `0` | Clean |
| Self-loop inflections | `0` | Clean |
| `table-tags` / `inflection-template` rows | `17,908` | Filtered at query time (`no-table-tags`, `es-conj`) |
| `error-unrecognized-form` / `form` rows | `277` (`157` forms) | Enclitics (`estame -> estar`, `dame -> dar`) and demonstrative cross-links (`este ↔ ese`) |
| `entries.etymology:control_or_invisible` | `53` | Stray `U+2060` / format chars from etymology trees (`china`, `georgia`, `magia`, `español`, `mapa`, `check`, `cheque`, `adobe`, `chino`, `jaque`) |
| `entries.etymology:wiki_markup` | `1` | `apertura` contains unexpanded chess template `[Alt: {{{square}}} black rook]` |
| `entries.non_target_script` | `629` | Mostly period-terminated abbreviations (`cf.`, `ext.`, `s.a.`, `etc.`, `adj.`, `adv.`, `it.`, `vs.`, `ee. uu.`) and `a4` |
| `entries.punct_or_digit_only` | `23` | `&`, `411`, `@`, `24/7`, `911`, `?`, `⸘ ‽`, `℆`, `9-1-1`, `“ ”` |
| `senses.boilerplate` (`See ...` regex) | `17` | Real `see X` stubs (`pariente: see parienta`, `parar: see pararlas`, `polvo: see polvos`, `roja: See La Roja.`, `cápita: see per cápita`); ~5 (`nos vemos`, `hasta luego`) are English `"see you later"` false hits |

---

## Actionable Recommendations

1. **Populate `entries.rank` and Rank Senses by Frequency / Lexical Priority at Build Time:** Populating `entries.rank` from `coverage-corpus-es.txt` (and reordering `senses.sort_order` so closed-class/core lexical POS beat `character`, letter-name nouns, `name`, and `abbreviation/initialism` senses, and prioritizing frequent lemmas like `haber`, `ser`, `poder`, `creer`, `sentir` over `her`, `e`, `podar`, `crear`, `sentar`) would eliminate **45+** of the 49 sampled defects at the DB source rather than relying solely on runtime `orderSenses()` heuristics.
2. **Filter `her` and Demonstrative Template Cross-Contamination in `inflections`:** Drop `error-unrecognized-form` rows where a demonstrative (`este`, `esta`, `estos`, `estas`, `ese`, `esa`, `esos`, `esas`, `aquel`) emits forms belonging to a different demonstrative lemma (`este ↔ ese`), and remove the corrupted singleton `saber -> se (base-form)` row.
3. **Normalize Period-Terminated Abbreviations (`etc.` → `etc`):** Add periodless lookup aliases (or strip trailing periods into `inflections` / `entries`) for common Spanish abbreviations (`etc.`, `cf.`, `ud.`, `sr.`) so tokenized reader text resolves `etc` (`R458`) directly.
4. **Sanitize `entries.etymology` Invisible Format Chars & Unexpanded Chess Markup:** Strip `U+2060` (and other `\p{Cf}` invisible markers) across all `53` affected etymologies (including `#407 español`) and strip or replace the unexpanded `{{{square}}}` diagram template in `apertura`.
5. **Expand Standalone `través` Entry:** Add the dominant prepositional/adverbial gloss `"across, through (chiefly in a través de); crosswise"` ahead of `"bend, turn"` on `través` (`#301`), and replace the dated `policía` `S0` gloss (`"Civility, polity..."`) with `"police; police department; police officer"`.
