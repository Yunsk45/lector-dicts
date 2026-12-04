# Esperanto (`eo`) Dictionary Quality Audit

- **Release tag:** `dict-eo-2026-11-13`
- **SHA-256:** `a5ed0cf33e9007140b73d0a07e96abef38017b99d87e1ddb66bc47dbf92000d3`
- **SQLite DB size:** `41.21 MB` (`134,553` entries, `137,486` senses, `227,023` inflections, `3,348` related forms)
- **Source:** Wiktionary (English edition) via kaikki.org (`kaikki.org-dictionary-Esperanto.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Audit date:** `2026-12-04`
- **Audit verdict:** **Excellent structural integrity and very low defect rate (`1.00%`)** — `478 / 500` (`95.6%`) direct-DB top-500 coverage (`477` exact, `1` inflection) with `0` `wrong_pos`, `0` `junk_entry`, and `0` `encoding_problem` defects in the 500-entry sample. Only `4` `S0` homograph hijacks (`ne`, `se`, `do`, `ho`) and `1` wrong winning `inflections` link (`nomiĝas` -> `mia nomo estas`) affect the top 500.

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Sample size** | `500` | Distinct dictionary entries resolved from `scripts/coverage-corpus-eo.txt` (cutoff rank `523`) |
| **Unique defective entries** | `5 / 500` | Counted at most once per sampled entry across all 5 defect categories |
| **Sample error rate** | `1.00%` (`1.0%`) | Exact proportion `5 / 500` |
| **95% Wilson CI** | `[0.43%, 2.32%]` | Two-sided Wilson score interval (`z = 1.96`, `n = 500`) |
| **1. `wrong_or_missing_first_sense`** | `4 / 500` (`0.8%`) | Compass abbreviations (`ne`, `se`) and letter names (`do`, `ho`) hijack `S0` on core words |
| **2. `wrong_pos`** | `0 / 500` (`0.0%`) | Zero NULL/invalid/non-lexical POS tags or POS-gloss contradictions at `S0` |
| **3. `broken_lemma_or_inflection_link`** | `1 / 500` (`0.2%`) | `nomiĝas` winning `inflections` row selects phrase `mia nomo estas` ahead of `nomiĝi` |
| **4. `junk_entry`** | `0 / 500` (`0.0%`) | Zero non-word artifacts, placeholders, foreign leaks, or garbage IPA in sample |
| **5. `encoding_problem`** | `0 / 500` (`0.0%`) | Zero mojibake, raw markup, HTML entities, invisible format chars, or non-NFC keys |
| **Top-500 raw coverage** | `478 / 500` (`95.6%`) | `477` `EXACT` + `1` `INFL` (`#433 necesas -> necesi`); `22` raw misses (`5` rule-resolved EO forms, `1` missing `km`, `16` corpus noise/typos) |

---

## Methodology & Sampling Notes

- **Sampling:** All `500` entries (`#001`–`#500`) were sampled sequentially from `scripts/coverage-corpus-eo.txt` (`5,000` tokens from a blended `eo.wikipedia` + OpenSubtitles list filtered to the 28-letter Esperanto alphabet and attested `>= 3×` in Tatoeba `epo`), skipping the `22` unresolved tokens to reach `500` resolved entries at cutoff rank `523`. `477` resolved via `EXACT` match and `1` via `INFL` (`#433 R451 necesas -> necesi`, with an additional `21` exact hits appearing between ranks `501` and `523`).
- **Manual & SQLite inspection:** Every line `#001`–`#500` of `eo-top500.txt` was reviewed manually, and all multi-POS entries, `form-of` targets, outgoing `inflections` rows, `related_forms`, `ipa`, and `etymology` fields were verified directly in read-only mode (`sqlite3 -readonly` / `bun:sqlite { readonly: true }`) against `/tmp/lector-dict-audit/dbs/dictionary-eo.db`.
- **Calibration safeguards applied:**
  - `ABBREV_S0` hints (`3` entries): `#007 ne` and `#051 se` are genuine `S0` homograph hijacks, whereas `#381 ekz` (`[noun] abbreviation of ekzemplo`, `ipa=[e ko zo]`) genuinely is an abbreviation and was **not** flagged.
  - Valid `[noun]` POS on `ne`, `se`, `do`, and `ho`: In line with the cross-language rubric and `en`/`es`/`fr`/`it` audits, `S0.pos = noun` on `"abbreviation of ..."` or `"The name of the Latin script letter ..."` is a valid Wiktionary POS for that hijacking sense (not a non-lexical tag like `character` or `name`), so these four entries are counted under `wrong_or_missing_first_sense` only (`wrong_pos = 0`).
  - Valid inflectional/participial `form-of` glosses (such as `#004 estas -> esti`, `#193 situanta -> situi`, `#492 gvidanto -> gvidi`, `#497 nomita -> nomi`) and reasonable `det`/`pron` overlap on possessives (`#176 liaj`, `#255 iliaj`, `#286 lian`, `#379 vian`, `#442 mian` tagged `pron` vs `siaj`/`sian` tagged `det`) were **not** flagged.
  - Inverted singular cell on base numeral `#038 unu` (`unu -> unuj (singular)`): noted below in Full-DB Structural Health rather than `broken_lemma_or_inflection_link` because `unu` is an uninflected base lemma and `unuj` (`unu + -j`, `"some, a small number"`) is its morphological plural rather than an unrelated homograph.

---

## Findings by Category

### 1. `wrong_or_missing_first_sense` — `4` issues found

Zero entries in the sample have missing senses or empty glosses. All `4` defects occur because `entries.rank` is `NULL` across the DB (`ranked_entries = 0`) and `senses.sort_order` preserves raw English Wiktionary section ordering, allowing uppercase compass abbreviations (`NE`, `SE`) and Esperanto letter names (`do`, `ho`) to precede ultra-high-frequency Esperanto function words at `S0`.

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#007` | `7` | `ne` | `[noun] abbreviation of nordeosto (“northeast”)` | `[particle]` no; not (currently `S1`–`S2`; note `nordeosto` is also a rare neologism for `nordoriento`) |
| `#051` | `51` | `se` | `[noun] abbreviation of sudeosto (“southeast”)` | `[conj]` if (currently `S1`) |
| `#053` | `53` | `do` | `[noun] The name of the Latin script letter D/d.` | `[adv]` therefore, then, so (with conclusion), indeed, however (currently `S1`) |
| `#274` | `283` | `ho` | `[noun] The name of the Latin script letter H/h.` | `[intj]` oh (currently `S1`) |

*(By contrast, `#001 la` (`[article] the`), `#343 nu` (`[intj] well` ahead of `S1` `norduesto`), and `#470 po` (`[prep]` ahead of `S1` letter `P/p`) order their dominant lexical meanings first.)*

### 2. `wrong_pos` — `0` issues found

`0 issues found` in the 500 sampled entries. All `500` `S0.pos` values are non-NULL valid Wiktionary POS tags consistent with their `S0.gloss` and Esperanto grammatical endings (`-o` nouns, `-a` adjectives, `-e` adverbs, `-i/-as/-is/-os/-us/-u` verbs). *(Minor non-`S0` quirk noted for completeness: `#405 prezidanto` has valid `S0` `[noun] president (of a company)` and `S1` `[noun] chairperson`, while `S2` `"singular present nominal active participle of prezidi"` is mis-tagged `[verb]` instead of `[noun]`.)*

### 3. `broken_lemma_or_inflection_link` — `1` issue found

Zero orphaned `inflections` rows, zero links to zero-sense entries, zero self-loops, and zero broken `form-of` chains appear in the sample. However, **1 inflected surface form** resolves its winning `inflections` row to a wrong phrase lemma:

| #Index | Corpus Rank | Word | Actual Winning `INFL` Link | Expected Link |
| --- | --- | --- | --- | --- |
| `#292` | `303` | `nomiĝas` | `rowid=26525`: `nomiĝas -> mia nomo estas (alternative)` (`[phrase] my name is ...`) ahead of `rowid=26526`: `nomiĝi (present)` | `nomiĝi` (`[verb] to be called, to be named`) as sole `inflections` target |

Because `entries.rank` is `NULL`, `selectInflectionLemmas` returns `mia nomo estas` first by `rowid`, mapping a general present-tense verb (`"is/am/are called"`) to a first-person phrase (`"my name is ..."`) and causing `formLinkMode("nomiĝas", "nomiĝi", "eo")` to fall back from `'auto'` to `'ask'` (`2` distinct lemmas in `inflections`).

### 4. `junk_entry` — `0` issues found

`0 issues found` in the 500 sampled entries. All `500` entries are genuine Esperanto headwords (or real abbreviations like `#381 ekz`, whose `[e ko zo]` IPA represents letter-by-letter pronunciation) with substantive English glosses or valid inflected `form-of` definitions.

### 5. `encoding_problem` — `0` issues found

`0 issues found` in the 500 sampled entries. Every sampled `word`, `ipa`, `etymology`, `senses.pos`, `senses.gloss`, and `related_forms` value is valid NFC UTF-8 with zero `U+FFFD`, zero HTML entities/tags, zero raw wiki/Lua markup, and zero stray invisible/control characters (excluding normal `\n` tree linebreaks in `etymology`).

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Direct-DB coverage:** `478 / 500` (**`95.6%`**) — `477` `EXACT` matches plus `1` `INFL` match (`#433 R451 necesas -> necesi`).
- **Breakdown of the `22` unresolved tokens:**
  1. **Productive Esperanto derivations & plurals resolved by `ReaderApp`'s `eo.ts` rule stage (`5`):**
     - `R164` `preparado` (*preparation*) → peels `-ad-` to `prepari` (`[verb] to prepare`)
     - `R187` `rezultigas` (*causes/brings about*) → peels `-ig-` to `rezulti` (`[verb] to result, ensue`)
     - `R364` `astronomia` (*astronomical*) → stem-vowel switch to `astronomio` (`[noun] astronomy`)
     - `R449` `futbalisto` (*footballer*) → peels `-ist-` to `futbalo` (`[noun] football, soccer`)
     - `R461` `studoj` (*studies*) → strips plural `-j` to `studo` (`[noun] study`)
  2. **Genuine missing standalone lexeme / abbreviation (`1`):**
     - `R356` `km` (*kilometro*) — missing from both `entries` and `inflections` (even punctuated `km.` is absent, though `kilometro` exists).
  3. **Likely corpus typo (`1`):**
     - `R136` `elde` — non-standard form absent from Esperanto dictionaries; almost certainly an `eo.wikipedia` keyboard typo for `ekde` (`R81`, *since*) or proper-name leak that passed Tatoeba attestation.
  4. **Foreign-language, URL, and proper-name corpus contamination (`15`):**
     - Foreign articles/prepositions/words from citations and titles: `der` (`R99`), `an` (`R114`), `del` (`R172`), `center` (`R194`), `the` (`R245`), `new` (`R287`), `les` (`R318`), `los` (`R320`), `van` (`R483`)
     - URL tokens: `http` (`R272`), `www` (`R299`), `com` (`R448`)
     - Given names: `ferenc` (`R436`), `charles` (`R464`), `james` (`R476`)
- **Runtime effective coverage:** Accounting for the `5` Esperanto words handled dynamically by `api/src/lib/lookup/lang/eo.ts`, effective lookup coverage across valid Esperanto tokens in the top 500 is **`483 / 484` (`99.79%`)**, missing only `km`.
- **Stored IPA coverage in sample:** `488 / 500` (`97.6%`) entries store `ipa`; the remaining `12` (`kvadrataj`, `alvenis`, `aferoj`, `konsiderata`, `sukcesis`, `publikigis`, `sciis`, `akiris`, `areoj`, `lokon`, `farita`, `opinias`) are synthesized deterministically at runtime via `esperantoHooks.ruleIpa` (`esperantoIpa()`).

---

## Full-DB Structural & Encoding Health

| Structural / Integrity Check | Full-DB Count | Concrete Samples & Notes |
| --- | ---: | --- |
| Total entries / senses / inflections | `134,553` / `137,486` / `227,023` | Plus `3,348` `related_forms`; `0` entries have `rank` populated (`sensesRanked = false`) |
| Zero-sense entries | `0` | Clean |
| Empty glosses / `NULL` POS senses | `0` / `0` | Clean |
| Orphaned inflections / to 0-sense lemma | `0` / `0` | Clean |
| Self-loop inflections | `0` | Clean |
| `table-tags` / `inflection-template` / `error-unrecognized-form` / `form` rows | `0` | Clean |
| Inverted `type = 'singular'` `inflections` rows | `7` | Plural headwords emitting singular base lemmas (`unu -> unuj`, `multa -> multaj`, `kelka -> kelkaj`, `gesinjoro -> gesinjoroj`, `spageto -> spagetoj`, `terpomfingro -> terpomfingroj`, `trafiklumo -> trafiklumoj`) |
| Phrase `type = 'alternative'` `inflections` rows | `14` | Includes `#292 nomiĝas -> mia nomo estas`, plus abbreviations (`k.c. <-> kc`, `k.s. <-> ks`, `mfb <-> mb`, `ndk <-> nd`, `nedankinde -> ne dankinde`) |
| `entries.etymology:control_or_invisible` | `6` | Stray `U+2060` WORD JOINER (`alfabeto`, `perso`, `ŝako`, `ŝakalo`, `bagdado`) and `U+202C` PDF (`muo`) from wiktextract etymology trees; none in top 500 |
| Wiki markup / HTML / `U+FFFD` / non-NFC DB-wide | `0` | Clean across all `entries`, `senses`, and `ipa` |
| `entries.punct_or_digit_only` | `2` | `&` (`conj`: abbreviation of `kaj`) and `'` (`punct`: elision apostrophe) |
| `entries.non_target_script` | `77` | Period-terminated abbreviations (`p.s.`, `n.`, `bv.`, `m.m.`, `resp.`, `n.b.`), `1a`, `ĉu vere?`, `ϗ`, and combining-mark examples (`◌́`, `◌̂`, `◌̆`) |
| `senses.boilerplate` (`See ...` regex) | `19` | `18` affix cross-ref entries (`-ota: See -ot-`, `-ita: See -it-`, `-ante: See -ant-`, `-uma: See -um-`) plus `1` English false hit (`ĝis la revido: see you later, goodbye`) |
| Missing stored `ipa` DB-wide | `91,639` (`68.11%`) | Only `42,914` entries store `ipa`; compensated at runtime by `esperantoIpa()` |

---

## Actionable Recommendations

1. **Populate `entries.rank` and Demote Letter Names / Compass Abbreviations (`ne`, `se`, `do`, `ho`):**
   - Rank entries from `scripts/coverage-corpus-eo.txt` at build time and reorder `senses` so core function words (`particle`, `conj`, `adv`, `intj`, `prep`, `pron`, `det`) rank ahead of `abbreviation of ...` and `The name of the Latin script letter ...` senses, fixing all `4` `S0` hijacks (`#007 ne`, `#051 se`, `#053 do`, `#274 ho`).
2. **Filter Phrase-Level `alternative` and Inverted `singular` Noise in `inflections`:**
   - Drop `inflections` rows where `type = 'alternative'` points to a multi-word `phrase` lemma (fixing `#292 nomiĝas -> mia nomo estas` so `nomiĝi` wins cleanly and `formLinkMode` returns `'auto'`), and filter the `7` inverted `type = 'singular'` rows (`unu -> unuj`, `multa -> multaj`, `kelka -> kelkaj`).
3. **Add Common Abbreviation & Frequent Derived Entries (`km`):**
   - Add an entry/alias for `km` (`[noun] abbreviation of kilometro`) so `R356 km` resolves directly, and optionally pre-populate frequent regular derivations/plurals (`preparado`, `rezultigas`, `astronomia`, `futbalisto`, `studoj`) if high direct-DB coverage without runtime rule fallback is desired.
4. **Sanitize Minor Full-DB Cleanup Items:**
   - Strip stray `U+2060` and `U+202C` invisible format characters from the `6` affected `etymology` rows, fix the `[verb]` POS tag on `prezidanto` `S2` (`nominal active participle`), and consider filtering non-Esperanto citation remnants (`der`, `the`, `http`, `www`, `com`, `elde`) when regenerating `scripts/coverage-corpus-eo.txt`.
