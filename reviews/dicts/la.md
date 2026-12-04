# Dictionary Quality Audit — Latin (`la`)

- **Release tag**: `dict-la-2026-12-02c`
- **SHA-256**: `12e98a3445e6fcc3a02e0cce605a4e9fbd35ccc1c40dadf5036b5007d8ab7b25`
- **DB size**: `264.61 MB` (`834,545` entries, `1,091,598` senses, `970,120` inflections, `51,567` related forms)
- **Source**: English Wiktionary (`kaikki.org-dictionary-Latin.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Schema flags**: `hasLemmaVariants=false`, `hasSourceWord=false`, `hasMarked=true`, `sensesRanked=false`
- **Audit sample**: 500 distinct entries resolved from `scripts/coverage-corpus-la.txt` (Dickinson College Commentaries Latin Core Vocabulary, 985 lemmas; cutoff rank `501`, fallback source used: `false`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **20 / 500** | Top-500 distinct entry sample |
| **Defect rate** | **4.0%** | 95% Wilson CI: **[2.6%, 6.1%]** |
| `wrong_or_missing_first_sense` | 19 | Homograph/inflection hijacks & archaic/narrow S0 senses |
| `wrong_pos` | 7 | Non-lexical/proper-name hijacks (`character`, `name`) or POS/gloss contradictions (`praesto`, `sapiens`) |
| `broken_lemma_or_inflection_link` | 0 | 0 orphans or dangling form-of targets in sample |
| `junk_entry` | 0 | All 500 sampled entries are valid Classical Latin words |
| `encoding_problem` | 0 | 0 errors in sampled keys/IPA/`marked`/senses/inflections |
| **Top-500 raw token coverage** | **99.8% (499 / 500)** | 498 exact + 1 inflection (`R4 que -> quae`); 1 miss (`R304 ve`) |

---

## Methodology & Sampling Notes

1. **Full bundle & DB verification**: Every entry `#001`–`#500` in `la-top500.txt` was reviewed line-by-line against Classical Latin usage (anchored to the Dickinson Core lemma list) and cross-checked in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-la.db`.
2. **Calibration against automated flags**:
   - `LETTER_OR_CHAR_S0` (`#020 a`) and `PROPER_NOUN_S0` (`#114 amor`, `#244 equus`) were confirmed as genuine defects, while two additional proper-noun hijacks above corpus rank 300 (`#314 ops`, `#324 inde`) were caught manually.
   - `FORM_OF_MISSING_TARGET` on `#016 sui` (`"the genitive of the reflexive pronoun meaning of himself, of herself..."`) is a **false positive** of the regex parser; its gloss is clear and accurate, and `INFL` links properly to `se` (`sē`).
   - Benign Wiktionary multi-row umbrella headers that define the core meaning directly (`#156 altus`, `#297 unde`, `#196 pes` `"a foot, in its senses as"`) and valid form-of glosses on genuine inflected surface forms (`#004 quae`, `#050 nos`, `#128 vos`, `#144 fio`, `#381 extremus`, `#428 ultimus`) were **not** counted as defects.
   - Notice `entries.rank` is `NULL` across the entire DB (`ranked_entries = 0`), and `senses` are stored in raw Wiktionary/kaikki dump order (`sensesRanked = false`).

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 19)

Nineteen entries fail at `sort_order=0` due to four recurring patterns:
1. **Homograph & abbreviation/character/proper-noun hijacks (7)**: `#020 a`, `#035 ac`, `#114 amor`, `#244 equus`, `#314 ops`, `#324 inde`, `#346 mundus`.
2. **Inflected/participle forms or minor POS beating the independent headword (5)**: `#154 fatum`, `#263 exercitus`, `#378 latus`, `#419 praesto`, `#474 facies`, plus `#479 prius`.
3. **Macron-folding collisions (3)**: `#075 quoque` (`quōque` abl. of `quisque` beats `quoque` "also"), `#378 latus` (`lātus` PPP of `ferō` beats `latus` "side" and `lātus` "wide"), `#462 furor` (`fūror` "to steal" beats `furor` "frenzy, fury").
4. **Archaic, diachronic, or narrow sub-sense before dominant Classical sense (4)**: `#078 sic`, `#163 puto`, `#278 par`, `#500 classis`.

| #Index | Corpus Rank | Word | Actual (DB `S0` / `marked`) | Expected `S0` |
| --- | --- | --- | --- | --- |
| `#020` | R20 | `a` | `[character] The first letter of the Latin alphabet, written in the Latin script.` (`marked=null`) | `[prep] apocopic form of ab` ("from, away from, by", `marked=ā`) |
| `#035` | R35 | `ac` | `[phrase] ante Christum` (`S1:[phrase] anno Christi`; `S2:[conj] alternative form of atque`) | `[conj] alternative form of atque` ("and, and also") |
| `#075` | R75 | `quoque` | `[pron] ablative common singular of quisque` (`marked=quōque`; `S1:[adv] also, likewise...`) | `[adv] also, likewise, besides, too` (`marked=quoque`) |
| `#078` | R78 | `sic` | `[adv] yes, indeed (If answering a question)` (`S1:[adv] thus, so, like this, in this way`) | `[adv] thus, so, like this, in this way` |
| `#114` | R114 | `amor` | `[name] "amor" or love): Love, God of Love, Cupid` (`S1:[noun] love, affection, devotion`) | `[noun] love, affection, devotion` |
| `#154` | R154 | `fatum` | `[verb] accusative supine of for` (`S1–S4` inflections of `fātus`; `S5:[noun] destiny, fate, lot`) | `[noun] destiny, fate, lot` |
| `#163` | R163 | `puto` | `[verb] to clean, cleanse` (`S1` prune; `S3–S5` consider, judge, suppose, think) | `[verb] to think, suppose, judge, consider, reckon` |
| `#244` | R244 | `equus` | `[name] The constellation Pegasus.` (`S1:[noun] horse`) | `[noun] horse` |
| `#263` | R263 | `exercitus` | `[verb] occupied, exercised, practised` (`S6:[noun] ... an army`) | `[noun] army` (`an exercised, disciplined body of men, an army`) |
| `#278` | R278 | `par` | `[adj] even (of a number)` (`S1:[adj] equal`) | `[adj] equal, like, matched` |
| `#314` | R315 | `ops` | `[name] alternative letter-case form of Ops (“the goddess of earth's riches and fertility”)` (`S1–S3:[noun] strength, power, resources, aid`) | `[noun] power, wealth, resources, assistance, help` |
| `#324` | R325 | `inde` | `[name] vocative of Indus` (`S1:[adj] vocative... Indus`; `S2:[adv] thence, from there`) | `[adv] thence, from there, from then on` |
| `#346` | R347 | `mundus` | `[adj] clean, pure; neat` (`S4:[noun] universe, world...`) | `[noun] world, universe, cosmos` |
| `#378` | R379 | `latus` | `[verb] perfect passive participle of ferō:` (`marked=lātus`; `S4:[adj] wide, broad`; `S7:[noun] side, flank`) | `[noun] side, flank` (`marked=latus`) / `[adj] wide, broad` |
| `#419` | R420 | `praesto` | `[adv] at hand, ready, present, here` (`S3–S8:[verb] to be preferable / excel / provide`) | `[verb] to excel, stand out, provide, offer, furnish` |
| `#462` | R463 | `furor` | `[verb] to steal, plunder` (`marked=fūror`; `S2:[noun] frenzy, fury, rage...`) | `[noun] frenzy, fury, rage, madness` (`marked=furor`) |
| `#474` | R475 | `facies` | `[verb] second-person singular future active indicative of faciō` (`S1–S2:[noun] make, form / face`) | `[noun] face, appearance, form, shape` |
| `#479` | R480 | `prius` | `[adj] nominative/accusative/vocative neuter singular of prior` (`S1–S2:[adv] previously, before`) | `[adv] previously, before, sooner, earlier` |
| `#500` | R501 | `classis` | `[noun] any one of the five divisions into which Servius Tullius divided the Roman citizenry` (`S2:[noun] fleet`) | `[noun] fleet` (`fleet; armed forces; group, class`) |

*Downstream inflection impact*: Because `senses` are unranked and `inflections` link inflected forms back to these entries, oblique forms inherit the hijacked `S0`: e.g., `fātī`/`fātō`/`fāta` → `[verb] accusative supine of for`; `exercitum`/`exercituī` → `[verb] occupied, exercised`; `faciēī`/`faciem` → `[verb] 2sg future of faciō`; `furōris`/`furōrem` → `[verb] to steal, plunder`; `lateris`/`latera` → `[verb] PPP of ferō:`; `mundī`/`mundō` → `[adj] clean, pure`; `opis`/`opem`/`opēs` → `[name] Ops`; `praestat`/`praestāre`/`praestitī` → `[adv] at hand`.

*Borderline non-defects worth noting*: `#325 senatus` opens with `S0:[noun] alternative letter-case form of Senātus (“the Roman Senate”)` (self-referential because `Senātus` folds to `senatus`, though acceptable since it includes the gloss in quotes plus `S1–S2` definitions); `#144 fio` opens with `[verb] first-person singular present passive indicative of faciō` ahead of `S1: to become, be made`; `#196 pes` opens with `"a foot, in its senses as"` (missing trailing colon before `S1: a human foot`).

---

### 2. Wrong Part of Speech (`wrong_pos`: 7)

Seven entries carry a non-lexical/proper-name `S0.pos` (`character`, `name`) on common words or a direct POS/gloss contradiction (`#419 praesto` `S2:[adv] to be at hand...`; `#449 sapiens` `verb` on strictly adjectival/nominal glosses). The remaining `9` lexical/phrase homograph entries (`ac`, `quoque`, `fatum`, `exercitus`, `mundus`, `latus`, `furor`, `facies`, `prius`) carry valid POS tags matching their own `S0.gloss` and are counted under Category 1 only under the calibrated POS rubric:

| #Index | Corpus Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | --- | --- | --- | --- |
| `#020` | R20 | `a` | `character` — `The first letter of the Latin alphabet...` | `prep` |
| `#114` | R114 | `amor` | `name` — `"amor" or love): Love, God of Love, Cupid` | `noun` |
| `#244` | R244 | `equus` | `name` — `The constellation Pegasus.` | `noun` |
| `#314` | R315 | `ops` | `name` — `alternative letter-case form of Ops (...)` | `noun` |
| `#324` | R325 | `inde` | `name` — `vocative of Indus` | `adv` |
| `#419` | R420 | `praesto` | `adv` — `at hand, ready, present, here` (with `S2:[adv] to be at hand...`) | `verb` |
| `#449` | R450 | `sapiens` | `verb` — `discerning, wise, judicious` (`S2:[verb] a wise man, sage, philosopher`) | `adj` (`S2: noun`) |

*Note on Wiktionary `Participle → verb`*: Entries whose `S0` gloss explicitly reflects a verbal participle (`#208 natus` `"born, arisen, made"`, `#456 adversus` `"set opposite, adverse, having been set against"`) follow wiktextract's convention and were not flagged; `#449 sapiens` was flagged because **all three** senses are strictly adjectival/nominal (`"discerning, wise, judicious"`, `"discrete"`, `"a wise man, sage, philosopher"`) with no `adj` or `noun` tags at all.

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 0)

**0 issues found** in the 500 sampled entries.

- All form-of targets resolve to populated entries (`quae → quī`, `nos → ego`, `vos → tū`, `sui → sē`, `fio → faciō`, `extremus → exter`, `ultimus → ulter`).
- All outgoing `inflections` rows from the 500 sampled entries resolve to valid entries with senses (`0` orphans, `0` zero-sense targets, `0` self-loops).
- *Non-blocking observation*: A build-script whitespace split on multi-word `forms` creates noisy alternative-form rows on already-exact entries (e.g., `#238 mons → quaranta` from `Mōns Quarantāna`; `#037 res → res, non verba`), and `S0` self-case-references (`#314 ops → Ops`, `#325 senatus → Senātus`) fold onto the same lowercase key, though `#325` carries substantive definitions (`S1–S2`) and `#314` is counted under `wrong_or_missing_first_sense` / `wrong_pos`.

---

### 4. Junk Entry (`junk_entry`: 0)

**0 issues found** in the 500 sampled entries.

Every sampled entry is a genuine Classical Latin lemma, with valid Classical IPA (one minor gap: `#436 rursus` has `ipa=NULL`, handled at runtime by `latinIpa` rule fallback in `api/src/lib/lookup/lang/la.ts`).

---

### 5. Encoding Problem (`encoding_problem`: 0)

**0 issues found** in the 500 sampled entries.

All 500 `entries.word`, `entries.ipa`, `entries.marked`, `senses.pos`, `senses.gloss`, and sampled `inflections` rows are clean NFC UTF-8 with zero `U+FFFD`, mojibake, HTML tags, or wiki markup. Combining macron+breve *anceps* markers (`egō̆`, `homō̆`, `ubī̆`, `modō̆`, `sanguī̆s`, `prī̆nceps`) in `entries.marked` are valid Unicode Latin notation (`\u014d\u0306` / `\u012b\u0306`). Five top-500 entries (`#006 non`, `#037 res`, `#228 ferrum`, `#289 cunctus`, `#386 iuvo`) contain `U+2060` (WORD JOINER) inside `/⁠...⁠/` etymology transliterations from Wiktionary's Lua formatting; these are harmless formatting characters in `entries.etymology` rather than defects.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw top-500 resolution**: **499 / 500 (99.8%)** (`498` exact, `1` via `inflections`, `0` fallback).
- **Unresolved token (1)**: Rank 304 **`ve`** (`raw_unresolved=1`, `genuine_missing_estimate=0`, `clitic_estimate=1`).
  - `ve` is the enclitic coordinating conjunction **`-ve`** ("or"), which already exists in `entries` under `word = '-ve'` (3 senses, IPA `[wɛ]`) and is stripped from host words at runtime by `affixStems({ clitics: ['que', 've', 'ne'], maxClitics: 1, minStem: 3 })` in `api/src/lib/lookup/lang/la.ts`.
  - Similarly, rank 4 **`que`** (enclitic **`-que`**) exists at `word = '-que'`; unhyphenated `que` in `coverage-corpus-la.txt` only matched `quae` because of a Medieval orthographic variant inflection `que → quae`.

---

## Full-DB Structural & Encoding Health

Across all `834,545` entries, `1,091,598` senses, and `970,120` inflections in `dictionary-la.db`:

| Check | Count | Notes |
| --- | --- | --- |
| `entries` with `rank IS NOT NULL` | `0` | Unranked DB (`ORDER BY i.rowid` on tie-breaks) |
| Zero-sense entries / empty gloss / NULL POS | `0` / `0` / `0` | Clean schema integrity |
| Orphaned / zero-sense / self-loop / table-tag inflections | `0` / `0` / `0` / `0` | Clean link integrity |
| `error-unrecognized-form` or `form` inflections | `1` | `adjective -> -us` (`type='form'`) |
| `entries.etymology:control_or_invisible` | `87` | Intentional Wiktionary `U+2060` around `/⁠...⁠/` transliterations |
| `entries.etymology:html` / `wiki_markup` | `1` / `1` | `diana` (`simul <i>t`), `memphis` (`[[mn-nfr|`) |
| `senses.gloss:wiki_markup` | `3` | `coeliger`, `dulcamara`, `extra omnes` |
| `entries.punct_or_digit_only` / `non_target_script` | `53` / `329` | Symbols (`&`, `♀`, `♂`, `=`) & phrases with punctuation/digits (`i.e.`, `e.g.`, `8va`) |
| `senses.boilerplate` / `senses.stub_lt2` | `8` / `2` | e.g., `sol: See Sōl.`, `venus: See venus.`, `an: "?"`, `iv: "4"` |

---

## Actionable Recommendations

1. **Add Latin `leadForms` / POS-priority rules in `scripts/build-dictionary.ts`**:
   - Demote `character`, `phrase`, `name`, and inflected verb/participle/case forms below core closed-class and high-frequency lexical POS tags (`prep`, `conj`, `adv`, `noun`, `adj`, `verb`) — fixing `#020 a` (`prep` `ā`), `#035 ac` (`conj`), `#114 amor`, `#244 equus`, `#314 ops`, `#324 inde`, `#154 fatum`, `#263 exercitus`, `#474 facies`, `#479 prius`.
   - Add explicit `leadForms` disambiguation for macron-folded and homograph collisions (`quoque` adv over `quōque`, `furor` noun over `fūror`, `latus` noun / `lātus` adj over PPP of `ferō`, `mundus` noun over `mundus` adj, `praesto` verb over `praestō` adv, and Classical sense order overrides for `sic`, `puto`, `par`, `classis`).
2. **Add `entries.rank` from a Classical Latin frequency list** (Dickinson Core + Perseus/LASLA corpus frequencies): currently `ranked_entries = 0`, so `inflections` tie-breaking relies purely on `rowid` insertion order.
3. **Fix multi-word `forms` splitting and `marked` selection in `scripts/build-dictionary.ts`**:
   - Avoid truncating multi-word forms with `.split(/\s+/)[0]` into `inflections` (which generated spurious `mons -> quaranta` and `res -> res, non verba`).
   - Re-evaluate `entries.marked` from the **winning lead sense's** canonical spelling rather than the first record encountered in the dump (`quoque` vs `quōque`, `furor` vs `fūror`, `a` vs `ā`).
4. **Normalize Wiktionary edge artifacts**: Strip `<i>`/wiki-markup residue in the 5 affected DB rows (`diana`, `memphis`, `coeliger`, `dulcamara`, `extra omnes`), drop `alternative letter-case form of <Self>` stubs when folded keys match (`senatus`, `ops`), and demote or fix `Participle -> verb` POS mapping on purely adjectival/nominal lemmas like `sapiens`.
