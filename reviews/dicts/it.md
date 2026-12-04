# Italian (`it`) Dictionary Quality Audit

- **Language:** Italian (`it`)
- **Release Tag:** `dict-it-2026-11-13`
- **File:** `dictionary-it.db` (`157.88 MB`)
- **SHA-256:** `38a730c9bf654dd919a70da485ddca2704a1dcbae50757839dce900df0cf37dc`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` / `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Full DB Totals:** `585,745` entries · `769,192` senses · `633,335` inflections · `33,494` related forms

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Sample Size** | `500` | Distinct entries resolved from `scripts/coverage-corpus-it.txt` (ranks `1..502`) |
| **Unique Defective Entries** | `48 / 500` | Every entry counted once across categories |
| **Defect Rate** | `9.6%` (`9.60%`) | 95% Wilson score CI: **[7.3%, 12.5%]** (`[7.32%, 12.50%]`) |
| **1. Wrong / Missing First Sense** | `39` | `character`/letter-name/abbreviation hijacks (`e`, `a`, `è`, `i`, `o`, `se`, `ci`, `ad`, `ti`, `ne`, `no`, `san`), rare Etymology-1 homographs (`sulla`, `era`, `bene`, `fu`, `gente`, `partito`, `stai`, etc.), and 1 gender error (`diversi`) |
| **2. Wrong POS (`S0.pos`)** | `6` | Non-lexical `character` (`e`, `a`, `è`, `i`, `o`) and `name` (`no`) at `S0` on core top-105 function words |
| **3. Broken Lemma / Inflection Link** | `11` | Unaccented verb forms severed from stressed `inflections` (`sia`, `hai`, `fosse`, `sto`, `sa`, `fai`, `state`, `devi`, `stai`), `stati` rank tie-break loss to `state`, and `trovare -> cercare un ago in un pagliaio` |
| **4. Junk Entry** | `0` | `0` issues found in top-500 sample (note `wordfreq` corpus artifacts below) |
| **5. Encoding Problem** | `0` | `0` issues found across `entries`, `senses`, and `inflections` in top-500 sample |
| **Raw Top-500 Coverage** | `99.6%` (`498 / 500`) | `498` exact hits, `0` inflection-only hits, `2` unresolved (`facebook`, `of`) |

---

## Methodology & Sampling Notes

- **Sampling:** All 500 lines (`#001`–`#500`) of `it-top500.txt` (resolved from `scripts/coverage-corpus-it.txt` starting at `di`, covering corpus ranks `R1`–`R502`) were manually audited and cross-checked directly with read-only SQLite queries against `dictionary-it.db`.
- **Automated Flag Calibration:** Automated hints in `it-top500.txt` (`DANGLING_COLON`: 10, `FORM_OF_MISSING_TARGET`: 33, `LETTER_OR_CHAR_S0`: 13, `ABBREV_S0`: 4, `PROPER_NOUN_S0`: 5) were treated strictly as triage leads, not verdicts:
  - **Multi-row inflection headers (`DANGLING_COLON`, 10 entries):** Entries such as `#069 sia`, `#134 siamo`, `#146 abbiamo`, `#193 sembra`, `#278 abbia`, `#315 siano`, `#328 basta`, `#330 fai`, `#436 parla`, `#462 trova` open with `"inflection of X:"` followed immediately by `S1`+ grammatical sub-tags (`first-person plural present indicative/subjunctive`, etc.). These are valid Wiktionary headers and were **not** flagged under category 1.
  - **Multi-word contractions & dual-lemma glosses (`FORM_OF_MISSING_TARGET`, 33 entries):** Glosses such as `"contraction of di + il"` (`#012 del`), `"third-person singular present indicative of avere and (obsolete) havere"` (`#024 ha`), `"alternative form of e for euphony..."` (`#054 ed`), `"apocopic form of grande m or f by sense"` (`#421 gran`), and `"Ellipsis of ex-fidanzato, ..."` (`#471 ex`) have valid target lemmas in the DB or self-contained definitions and were **not** flagged as broken links.
  - **`wordfreq` apostrophe-split fragments (`l`, `d`, `c`, `n`, `s`, `m`, `b`, `po`, and English leak `the`):** Because `wordfreq` strips apostrophes when building `coverage-corpus-it.txt` (ranks `R1`–`R502`), apostrophe-elided forms (`l'`, `d'`, `c'`, `n'`, `s'`, `m'`, `po'`) appear in the corpus as bare tokens (`#013 l`, `#049 d`, `#056 c`, `#232 n`, `#333 s`, `#395 m`, `#465 b`, `#154 po`). The apostrophe forms (`l'`, `d'`, `c'`, `n'`, `s'`, `m'`, `po'`) all exist properly in `dictionary-it.db`. Where the bare token is **not** a standalone Italian word (`l`, `d`, `c`, `n`, `s`, `m`, `b` -> `[character]`, and bare `po` -> `[name] Po (a river in Italy)`), it was **not** flagged. Likewise, `#287 the` reflects English `the` leaking into the `wordfreq` web corpus alongside `R477 of` and `R419 facebook`; inside `dictionary-it.db`, `the` validly records the nonstandard Italian spelling of `tè` ("tea") and was **not** flagged as junk.
  - **Standalone Italian words hijacked by letters/abbreviations/proper nouns:** Unlike `l`/`d`/`c`, bare `#002 e`, `#006 a`, `#011 è`, `#014 i`, `#036 o`, `#028 se`, `#039 ci`, `#041 ad`, `#047 ti`, `#080 ne`, `#103 no`, and `#376 san` are core standalone Italian words whose primary meanings are displaced at `S0`. All 12 were flagged.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`39` issues)

Thirty-nine entries suffer from wrong or missing `S0` definitions—dominated by two systemic causes: (a) Wiktionary `character`, letter-name, and abbreviation sections preceding core function words (`e`, `a`, `è`, `i`, `o`, `se`, `ci`, `ad`, `ti`, `ne`, `no`, `san`), and (b) unranked Etymology-1 / alphabetical POS ordering (`sensesRanked: false`, `entries.rank IS NULL`) letting rare nouns or adjectives beat core verbs, adverbs, prepositions, or inflections (`sulla`, `era`, `bene`, `fu`, `gente`, `partito`, `stai`, etc.), plus one outright gender error (`diversi`) and one missing plural article sense (`i`).

| #Index | Rank | Word | Actual (`S0`) | Expected |
| --- | --- | --- | --- | --- |
| `#002` | `R2` | `e` | `[character] The fifth letter of the Italian alphabet, called e and written in the Latin script.` | `[conj] and` (`S2`) |
| `#006` | `R6` | `a` | `[character] The first letter of the Italian alphabet, called a and written in the Latin script.` | `[prep] to, at, in, by` (`S4+`) |
| `#011` | `R11` | `è` | `[character] Used to disambiguate words ending in a stressed ⟨-e⟩, regardless of its pronunciation` | `[verb] third-person singular present indicative of essere; is` (`S3`) |
| `#014` | `R14` | `i` | `[character] The ninth letter of the Italian alphabet, called i and written in the Latin script.` (sole sense) | `[article] the` (masculine plural definite article; mis-extracted to `i/languages a to l`) |
| `#028` | `R28` | `se` | `[noun] abbreviation of sudest; southeast` | `[conj] if, whether` (`S1`–`S2`) |
| `#036` | `R36` | `o` | `[character] The thirteenth letter of the Italian alphabet, called o and written in the Latin script.` | `[conj] or` (`S2`) |
| `#039` | `R39` | `ci` | `[noun] The name of the Latin script letter C/c.; cee` | `[pron] us, ourselves, to us` / `[adv] there` (`S1`–`S7`) |
| `#041` | `R41` | `ad` | `[noun] initialism of amministratore delegato (“CEO”)` | `[prep] alternative form of a for euphony, especially before /a/; to, at, in` (`S1`) |
| `#047` | `R47` | `ti` | `[noun] The name of the Latin script letter T/t.; tee` | `[pron] accusative/dative of tu; you` (`S1`–`S2`) |
| `#050` | `R50` | `era` | `[noun] age, epoch, period` | `[verb] third-person singular imperfect indicative of essere` ("was", `S2`) |
| `#080` | `R80` | `ne` | `[noun] abbreviation of nordest; northeast` | `[adv]`/`[pron]` from there; of it, of them, about this (`S1`–`S6`) |
| `#098` | `R98` | `sulla` | `[noun] plant of the genus Sulla, particularly Sulla coronaria.` | `[contraction] contraction of su la; on the` (`S1`) |
| `#103` | `R103` | `no` | `[name] abbreviation of Novara: a city in the Piedmont region, Italy` | `[particle] no` (`S2`) |
| `#112` | `R112` | `bene` | `[adj] upper-class, posh, high` | `[adv] well, nicely, OK, right` (`S1`) |
| `#153` | `R153` | `fine` | `[adj] thin` | `[noun] end` (`S4`) |
| `#201` | `R201` | `fu` | `[adj] deceased, late` | `[verb] third-person singular past historic of essere` ("was", `S1`) |
| `#202` | `R202` | `gente` | `[adj] noble` | `[noun] people, guys, folks` (`S6`) |
| `#218` | `R218` | `tipo` | `[adj] standard, model, average, stock` | `[noun] type, kind, sort` / `person, guy` (`S3`–`S4`) |
| `#224` | `R224` | `nuova` | `[noun] news` | `[adj] feminine singular of nuovo` ("new", `S1`) |
| `#227` | `R227` | `verso` | `[noun] verse` | `[prep] toward` (`S3`) |
| `#255` | `R255` | `nulla` | `[det] feminine singular of nullo` | `[adv]`/`[noun]`/`[pron]` nothing, anything (`S1`–`S3`) |
| `#261` | `R261` | `credo` | `[noun] creed` | `[verb] first-person singular present indicative of credere` ("I believe", `S1`) |
| `#292` | `R292` | `sito` | `[adj] situated, located, lying` | `[noun] site, location, website` (`S1`–`S5`) |
| `#297` | `R297` | `pure` | `[adj] feminine plural of puro` | `[adv] too, also, as well` (`S1+`) |
| `#298` | `R298` | `spesso` | `[adj] thick` | `[adv] often` (`S3`) |
| `#346` | `R346` | `state` | `[noun] alternative form of estate` (Tuscan "summer") | `[verb] feminine plural of stato` / `2pl of stare` (`S1`–`S4`) |
| `#363` | `R363` | `bella` | `[noun] beauty, belle (beautiful woman)` | `[adj] feminine singular of bello` (`S5`) |
| `#364` | `R364` | `diversi` | `[adj] feminine plural of diverso` | `[adj] masculine plural of diverso` / `[det] several` (`S1`) |
| `#373` | `R373` | `possa` | `[noun] power, strength, vigour` | `[verb] first/second/third-person singular present subjunctive of potere` (`S1`) |
| `#376` | `R376` | `san` | `[noun] san (Greek letter)` | `[noun] apocopic form of santo saint` (`S1`) |
| `#392` | `R392` | `dagli` | `[verb] compound of da', the second-person singular imperative form of dare, with gli` | `[contraction] contraction of da + gli: from the` (`S1`) |
| `#411` | `R411` | `tratta` | `[noun] act of pulling` | `[verb] inflection of trattare` (e.g., *si tratta di*, `S9`–`S11`) / `[noun] trade` (`S7`) |
| `#419` | `R420` | `forte` | `[noun] fort, fortress` | `[adj] strong, loud` (`S2`–`S3`) |
| `#427` | `R428` | `unica` | `[noun] only thing` | `[adj] feminine singular of unico` (`S2`) |
| `#428` | `R429` | `uso` | `[adj] used, accustomed` | `[noun] use, usage` (`S1`–`S2`) |
| `#437` | `R438` | `partito` | `[adj] party per pale; divided into two equal parts vertically` | `[noun] party, political party` (`S1`) / `[verb] past participle of partire` (`S4`) |
| `#442` | `R443` | `avanti` | `[adj] previous, prior, last` | `[adv] forward, ahead, onward` (`S1`) |
| `#448` | `R449` | `minuti` | `[adj] masculine plural of minuto` (*tiny, minute, emaciated, thin*) | `[noun] plural of minuto` ("minutes", `S1`) |
| `#481` | `R483` | `stai` | `[noun] plural of staio` ("bushel") | `[verb] 2sg present indicative / imperative of stare` (`S1`–`S3`) |

*(Note: Sense-ordering bugs on `#002 e`, `#039 ci`, `#098 sulla`, and `#112 bene` also propagate into form-of descriptions of `#054 ed`, `#312 ce`, `#250 sulle`, and `#269 ben`, which themselves have accurate `S0` glosses and valid target lemmas; similarly `#475 media` links to `medio` whose `S0` outside the top 500 is `[noun] middle finger, tall man` ahead of `S1 [adj] mean, average`.)*

---

### 2. Wrong Part of Speech (`6` issues)

Six top-105 function words carry a non-lexical `S0.pos` (`character` or `name`) due to homograph hijack at `sort_order = 0`. (Abbreviations and letter names tagged `noun`—such as `#028 se`, `#039 ci`, `#041 ad`, `#047 ti`, `#080 ne`, `#376 san`—are valid Wiktionary `noun` tags matching their hijacking `S0` glosses and are counted under Category 1 only.)

| #Index | Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`pos`) |
| --- | --- | --- | --- | --- |
| `#002` | `R2` | `e` | `[character] The fifth letter of the Italian alphabet, called e...` | `conj` |
| `#006` | `R6` | `a` | `[character] The first letter of the Italian alphabet, called a...` | `prep` |
| `#011` | `R11` | `è` | `[character] Used to disambiguate words ending in a stressed ⟨-e⟩...` | `verb` |
| `#014` | `R14` | `i` | `[character] The ninth letter of the Italian alphabet, called i...` | `article` |
| `#036` | `R36` | `o` | `[character] The thirteenth letter of the Italian alphabet, called o...` | `conj` |
| `#103` | `R103` | `no` | `[name] abbreviation of Novara: a city in the Piedmont region, Italy` | `particle` |

---

### 3. Broken Lemma or Inflection Link (`11` issues)

All 500 sampled entries have valid target entries for their `form-of` glosses (0 dangling `form-of` targets and 0 orphan/zero-sense `inflections` rows). However, **11 entries** have corrupted or wrong-homograph winning links in the `inflections` table. Nine of these (`sia`, `hai`, `fosse`, `sto`, `sa`, `fai`, `state`, `devi`, `stai`) share one systemic root cause: **76.7% (`485,630 / 633,335`) of Italian `inflections.inflected_form` rows retain editorial stress diacritics** (`sìa`, `hài`, `fósse`, `stò`, `sà`, `fài`, `stàte`, `dèvi`, `stài`) that never appear in real Italian orthography. As a result, unaccented verb forms fail to match their true verb lemmas in `inflections` and get captured by rare unstressed homographs (`faio`, `staio`, `fossa`, `devio`, `sio`, `estate`, `ai`, `sto bene`, `so`). Additionally, `#163 stati` loses its `inflections` tie-break to Tuscan `state` because `entries.rank` is `NULL`, and `#347 trovare` carries a truncated multi-word idiom link.

| #Index | Rank | Word | Actual (`inflections` winning link) | Expected |
| --- | --- | --- | --- | --- |
| `#069` | `R69` | `sia` | `sio (feminine)` (`[det] obsolete form of suo`) | `essere` (stored as stressed `sìa`) |
| `#109` | `R109` | `hai` | `ai (alternative)` (`[contraction] contraction of a i`) | `avere` (stored as stressed `hài`) |
| `#163` | `R163` | `stati` | `state (plural)` (`[noun] alternative form of estate`, Tuscan "summer") ahead of `stato` | `stato` ("states" / m.pl. "been") |
| `#194` | `R194` | `fosse` | `fossa (plural)` (`[noun] pit, hole`) | `essere` (stored as stressed `fósse`) |
| `#211` | `R211` | `sto` | `sto bene (alternative)` (`[phrase] I'm fine`) | `stare` (stored as stressed `stò`) |
| `#301` | `R301` | `sa` | `so (feminine)` (feminine of archaic possessive `so` = `suo`) | `sapere` (stored as stressed `sà`) |
| `#330` | `R330` | `fai` | `faio (plural)` (`[noun] any plant of the Phaius taxonomic genus`) | `fare` (stored as stressed `fài`) |
| `#346` | `R346` | `state` | `estate (alternative,Tuscany)` (`[noun] summer`) ahead of `stato`; `stare` absent | `stato` / `stare` (`stare` stored as stressed `stàte`) |
| `#347` | `R347` | `trovare` | `cercare un ago in un pagliaio (alternative)` (`[verb] to look for a needle in a haystack`) | No spurious idiom link on base infinitive `trovare` |
| `#470` | `R471` | `devi` | `devio (masculine,plural)` (`[adj] circuitous, detouring from the main road`) | `dovere` (stored as stressed `dèvi`) |
| `#481` | `R483` | `stai` | `staio (masculine,plural)` (`[noun] bushel (container)`) | `stare` (stored as stressed `stài`) |

*(Note: `#004 il`, `#016 le`, and `#034 gli` also carry a secondary `inflections` row pointing to the Wiktionary subpage artifact `i/languages a to l`, though their leading `inflections` rows point to valid articles `la`/`lo`.)*

---

### 4. Junk Entry (`0` issues)

`0 issues found` in the 500 sampled entries.

---

### 5. Encoding Problem (`0` issues)

`0 issues found` across `entries.word`, `entries.ipa`, `entries.etymology`, `senses.pos`, `senses.gloss`, and `inflections` in the 500 sampled entries.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw Coverage:** `498 / 500` (**`99.6%`**), all `498` via exact `entries.word` lookup (`0` inflection-only hits, `0` fallback hits).
- **Unresolved Tokens (`2 / 500`):**
  1. `R419 facebook` — English social-media brand name.
  2. `R477 of` — English preposition leaked into the `wordfreq` Italian web corpus.
- **Native Missing Estimate:** **`0`** native Italian words missing from the top 500 (`agglutinative_or_clitic_estimate: 0`).
- **Corpus Noise Note:** In addition to `facebook` and `of`, `wordfreq` introduces `the` (`R287`, English leak matching Italian misspelling `tè`) and 8 apostrophe-stripped fragments (`l`, `d`, `c`, `po`, `n`, `s`, `m`, `b`); in ReaderApp, the tokenizer preserves apostrophes and resolves `l'`, `d'`, `c'`, `po'`, `n'`, `s'`, `m'` directly against `entries`.

---

## Full-DB Structural & Encoding Health

| Structural / Integrity Metric | Full-DB Count | Details & Impact |
| --- | --- | --- |
| `ranked_entries` (`entries.rank IS NOT NULL`) | `0` (`0%`) | No frequency ranking stored; `inflections` tie-breaks fall back to arbitrary `rowid` order (causing e.g. `stati -> state` ahead of `stato`). |
| `zero_sense_entries` | `0` | Clean. |
| `empty_gloss_senses` / `null_pos_senses` | `0` / `0` | Clean. |
| `orphaned_inflections` / `inflections_to_zero_sense` / `self_loop` / `table_tag` | `0` / `0` / `0` / `0` | All `inflections` lemmas exist in `entries` with >=1 sense. |
| `error_unrecognized_form` / `form` inflections | `30` | Includes `#363 bella -> bello` (`error-unrecognized-form`, valid target) plus Wiktionary table-label leaks on `essere` (`infinitive`, `subjunctive`, `imperative`, `archaic` with `type='form'`). |
| Editorial stress marks in `inflections.inflected_form` | `485,630` (`76.7%`) | `454,640` (`71.8%`) carry **non-final** stress diacritics (`abbiàmo`, `fósse`, `fài`, `dèvi`, `stài`, `èra`, `sìa`) absent from real Italian orthography, breaking inflection lookup for any surface form lacking a standalone `entries` row. |
| Auxiliary & canonical rows in `inflections` | `13,653` / `13,141` | `avére`/`èssere` tagged `auxiliary` on multi-word idioms, and stressed canonical infinitives (`avére`, `stàre`). |
| Wiktionary subpage leakage (`entries.word LIKE '%/%'`) | `5` | Includes **`i/languages a to l`** holding the missing `[article] the` sense of `i` (`R14`) and linked from `il`, `le`, `gli`. |
| `entries.etymology:control_or_invisible` | `17` | All 17 are `U+2060` (WORD JOINER) inside Kaikki `/⁠...⁠/` IPA etymology wrappers (outside top 500; 0 in `word`, `ipa`, `gloss`, `inflections`). |
| `entries.punct_or_digit_only` | `16` | Non-word entries such as `6`, `&`, `£`, `×`, `24/7`, `^`, `'`, `°`, `112`, `”`. |
| `entries.non_target_script` | `405` | Primarily abbreviations with periods/slashes (`i.e.`, `p.es.`, `nov.`, `b&b`, `c/o`), spaced multi-word idioms (`che sarà, sarà`), and combining mark `◌̀`. |
| `senses.boilerplate` | `24` | Bare `See ...` cross-references (`mo: See da mo.`, `rompere: See rompersi.`, `stupire: See stupirsi.`). |

---

## Actionable Recommendations

1. **Populate `entries.rank` and Rank Senses by Usage Frequency:** Populate `entries.rank` from Italian corpus frequencies and demote `character`, letter-name, abbreviation/initialism, heraldic/botanical, and archaic/dialectal senses behind core closed-class (`conj`, `prep`, `pron`, `article`, `contraction`, `particle`) and high-frequency lexical (`verb`, `adv`, `noun`, `adj`) senses. This alone eliminates **38 of the 39** `wrong_or_missing_first_sense` defects (all except `diversi` and missing `i` article) and all **6** `wrong_pos` defects.
2. **Strip Non-Final Editorial Stress Diacritics in `inflections.inflected_form`:** Normalize Italian stress marks (`àèéìíîòóù` on non-final syllables, `454,640` rows) during dictionary build (`scripts/build-dictionary.ts`)—while preserving genuine final stressed vowels (`è`, `può`, `sarà`, `parlò`, `città`)—and order `inflections` candidates by lemma `rank`. This fixes **9 of the 11** broken inflection links (`sia`, `hai`, `stati`, `fosse`, `sto`, `sa`, `fai`, `state`, `devi`, `stai`—10 including `rank` tie-break on `stati`) and restores inflection lookup across the entire Italian verbal paradigm.
3. **Fix Wiktionary `/languages` Subpage Extraction (`i/languages a to l`):** Strip `/languages ...` suffixes or merge `i/languages a to l` into `i` at extract/build time so `#014 i` recovers its `[article] the` sense and `il`/`le`/`gli` point to `i`.
4. **Patch Upstream Extraction & Data Cleanliness Bugs:**
   - Correct `#364 diversi` `S0` gloss from `"feminine plural of diverso"` to `"masculine plural of diverso"` (or drop the erroneous Wiktionary line).
   - Drop `trovare -> cercare un ago in un pagliaio` (corrupted multi-word `alternative` extraction) and filter conjugation-table header strings (`infinitive`, `subjunctive`, `imperative`, `archaic` with `type='form'`) from `inflections`.
   - Filter the `16` punctuation/digit-only entries, `24` bare `See ...` boilerplate senses, and `U+2060` word joiners from `etymology`.
