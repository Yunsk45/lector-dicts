# Dictionary Quality Audit — Koine / Ancient Greek (`grc`)

- **Release tag**: `dict-grc-2026-11-13`
- **SHA-256**: `8a32a17bfc8c22e04714b9201b4142e8c0c007bd3b20dd7c0e568aa9b7e4b8c9`
- **DB size**: `294.43 MB` (`66,059` entries, `96,289` senses, `1,946,607` inflections, `36,502` related forms)
- **Source**: English Wiktionary (`kaikki.org-dictionary-AncientGreek.jsonl`, dump `2026-10-30`, CC BY-SA 4.0) + MorphGNT supplemental inflections & NT lemma ranks (`5,049` ranked entries)
- **Schema flags**: `hasLemmaVariants=false`, `hasSourceWord=false`, `hasMarked=false`, `sensesRanked=false`
- **Audit sample**: 500 distinct entries resolved from `scripts/coverage-corpus-grc.txt` (Greek NT MorphGNT/SBLGNT top-5,000 tokens with printed grave/acute accents intact; cutoff rank `568`, fallback source used: `false`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **45 / 500** | Top-500 distinct entry sample |
| **Defect rate** | **9.00%** (`9.0%`) | 95% Wilson CI: **[6.79%, 11.83%]** (`[6.8%, 11.8%]`) |
| `wrong_or_missing_first_sense` | 44 | Bare Wiktionary headers (13), archaic/Mycenaean/Homeric S0 (10), homograph/adj-before-noun hijacks (21) |
| `wrong_pos` | 4 | Mythological/proper `name` on common words (`ἕως`, `οὐρανῷ`, `ὥρᾳ`, `προφήτου`) |
| `broken_lemma_or_inflection_link` | 0 | 0 orphans, 0 broken `form-of` targets, 0 wrong winning `INFL` lemmas in sample |
| `junk_entry` | 0 | All 500 sampled entries are genuine Greek words/forms |
| `encoding_problem` | 1 | Raw `:Template:` syntax in `#066 τε` S0 (`11` benign `U+2060`/`U+202C` etymology wrappers noted below) |
| **Top-500 raw token coverage** | **100.0% (500 / 500)** | `367` exact + `133` via `inflections` (`0` fallback, `0` unresolved) |

---

## Methodology & Sampling Notes

1. **Full bundle & DB verification**: Every line `#001`–`#500` in `grc-top500.txt` was inspected manually alongside all `senses` rows, `etymology`, `ipa`, `related_forms`, outgoing `inflections`, and runtime `buildEntry` resolution in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-grc.db`.
2. **Calibration against automated flags and runtime behavior**:
   - `DANGLING_COLON` (`21` hits): `20` are valid multi-row Wiktionary `inflection of X:` headers whose grammatical sub-senses sit at `S1+` and whose target lemma exists cleanly (`λέγει`, `αὐτόν`, `πάντα`, `ἡμέρας`, `πρῶτον`, `ἁμαρτίας`, `πίστει`, `καρδίας`, `ἔχετε`, `ἅγιον`, `ἀληθείας`, `ὅλον`, `ἐκκλησίας`, `ποιεῖ`, `δύνασθε`, `ἔχοντα`, `ἕτερον`, `δυνάμει`, `βασιλείας`, `ποιήσω`) and were **not** counted as defects. Only `#192 κύριον` was flagged because its `adj` header precedes the `noun` sense, routing runtime lookup to `main; major` instead of `lord; master`.
   - `PROPER_NOUN_S0` (`10` hits `≤ R300`): `9` are genuine biblical NT proper names (`#038 ἰησοῦς`, `#049 ἰησοῦ`, `#058 χριστοῦ`, `#105 ἰησοῦν`, `#125 χριστῷ`, `#128 πέτρος`, `#161 παῦλος`, `#182 χριστός`, `#235 ἰωάννης`, plus `#284`–`#496` `ἀβραάμ`, `μωϋσῆς`, `ἰερουσαλήμ`, `ἰωάννου`, `ἱεροσόλυμα`, `ἰσραήλ`, `γαλιλαία`, `ἰωάννην`, `σίμων`, `δαυίδ`, `ἰωσήφ`, `ἡρῴδης`) and were **not** flagged. Only `#094 ἕως` (`Ἠώς` = goddess Eos) was confirmed as a hijack — along with `#369 οὐρανῷ` (`Οὐρανός` = Uranus), `#450 ὥρᾳ` (`Ὥρα` = Hora), `#472 προφήτου` (`[name]` on common noun `προφήτης`), and `#494 ἀγαπητοί` (`Ἀγαπητός` = Agapetus) above corpus rank 300.
   - `FORM_OF_MISSING_TARGET` (`1` hit): `#378 ἀνίστημι` (`"active of the present, imperfect, future..."`) is a genuine `wrong_or_missing_first_sense` defect (bare morphological section header parsed as `S0` with no gloss), though not a `broken_lemma_or_inflection_link` since `ἀνίστημι` is itself the lemma.
   - **Strict `wrong_pos` rule**: Only non-lexical/proper-name `S0.pos` hijacks on common words (`#094 ἕως`, `#369 οὐρανῷ`, `#450 ὥρᾳ`, `#472 προφήτου`) were counted in `wrong_pos`; valid lexical homographs (`adv`/`conj`/`adj`/`noun`/`verb` matching their own `S0.gloss`) were counted solely under `wrong_or_missing_first_sense`.
   - **Non-defective cross-references & Classical polysemy**: Valid `"alternative form of"` / `"unstressed form of"` / `"accented form of"` / `"Attic form of"` entries whose target lemma exists (`#018 οὐκ`, `#063 ἐξ`, `#122 οὐχ`, `#139 εἰμι`, `#153 εἰσιν`, `#167 εἴ`, `#187 ἐστε`, `#228 τινες`, `#259 φῶς`, `#300 μωϋσῆς`, `#319 ἰερουσαλήμ`, `#331 θέλω`, `#423 ἐσμεν`, `#424 τινα`) and valid Classical primary senses (`#091 πνεῦμα` `air`/`wind`, `#152 ἐνώπιον` `face to face`, `#206 χάρις` `beauty/grace`, `#375 νόμος` `usage; custom`, `#398 δαιμόνιον` `divine Power`, `#402 κόσμος` `order`, `#426 λαλέω` `talk, chat`, `#451 ἁμαρτία` `error, fault`) were **not** flagged. *(Note: `ReaderApp`'s `GRAMMATICAL_TAG_WORDS` in `api/src/lib/lookup/entry.ts` does not yet list `unstressed`/`accented`/`Attic`/`strengthened`, so `buildEntry` leaves `#139 εἰμι`, `#153 εἰσιν`, `#167 εἴ`, `#187 ἐστε`, `#228 τινες`, `#423 ἐσμεν`, `#424 τινα` unexpanded at runtime despite valid DB targets.)*

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 44)

Forty-four sampled entries fail at `sort_order=0` due to three systemic patterns in raw Wiktionary (`kaikki`) ordering:

1. **Bare Wiktionary grammatical/morphological headers or stubs with no direct gloss (13)**:
   - Eight top-115 prepositions open with `[with genitive]` at `S0`: `#024 ἐπί`, `#034 διά`, `#047 περί`, `#048 κατά`, `#053 μετά`, `#073 ὑπό`, `#089 ὑπέρ`, `#103 παρά`.
   - Two core conjunctions open with `subordinating conjunction`: `#009 ὅτι`, `#023 ἵνα`; `#035 ὡς` opens with `the introduction to similes`.
   - `#324 πιλᾶτος` opens with truncated `"A Roman cognomen — famously held by"`; `#378 ἀνίστημι` opens with `"active of the present, imperfect, future, and first aorist..."`; and `#413 ἀποθνῄσκω` opens with bare `"strengthened form of θνῄσκω (thnēískō) with the same meaning"` ahead of `S1: to die`.
2. **Homeric, Mycenaean, archaic, or etymological senses beating standard Classical/Koine meanings (10)**:
   - `#067 λέγω` (`"to put in order, arrange, gather"` ahead of `S2: to say; to speak`), `#068 ὅς` (`"this"` ahead of `S1: who, which, that`), `#096 οὗ` (Epic enclitic `"of him/her/it"` ahead of `S2: gen. sg. of ὅς` / `S4: where`), `#156 ὥστε` (`[adv] as` ahead of `S2:[conj] therefore, consequently`), `#265 ἄχρι` (`[adv] to the very bottom, utterly` ahead of `S1-S6: until, as far as`), `#285 βασιλεύς` (Mycenaean `"chief, master"` ahead of `S1: emperor, king`), `#328 εὐαγγέλιον` (Homeric `"a reward for good news"` ahead of `S1: good news`, `S2: gospel`), `#371 δόξα` (Homeric `"expectation"` ahead of `S1: opinion, judgement` and `S2: glory, honor`), `#136 ἀποκρίνομαι` (points only to active `ἀποκρίνω`, whose `S0` is `"to separate, set apart"` and buries `"to answer, reply"` at `S4`), `#066 τε` (obscure discourse gloss `"you see; right; well :Template:..."` ahead of `S1-S2:[conj] and`).
3. **Homograph, letter-name, proper-noun, and secondary adjective-before-noun hijacks (21)**:
   - Function/common words hijacked by rare homographs or letter names: `#007 αὐτοῦ` (`[adv] here, there` vs `gen. sg. of αὐτός`), `#010 τῷ` (`[conj] then, thereupon` vs article `ὁ`), `#016 τῇ` (`[adv] here; there` vs article `ὁ`), `#022 πρός` (`[adv] besides, over and above` vs prep), `#140 εἶ` (`Old name of the letter ε` vs `2sg of εἰμί`), `#240 ζωή` & `#266 ζωῆς` (`ζωός` adj `"alive"` ahead of `ζωή` `"life"`), `#464 ποιῶν` (`ποιός`/`ποῖος` det gen. pl. ahead of `S3: pres. act. ptcp. of ποιέω`).
   - Mythological/personal proper names beating common nouns/conjunctions: `#094 ἕως` (`Ἠώς` Eos), `#369 οὐρανῷ` (`Οὐρανός` Uranus), `#450 ὥρᾳ` (`Ὥρα` Hora), `#494 ἀγαπητοί` (`Ἀγαπητός` Agapetus).
   - Secondary adjectival senses/form-ofs preceding dominant nouns: `#082 κύριος` (`main; major; primary; principal` at `S0-S4` ahead of `S5: lord; master; God`), `#059 κυρίου`, `#115 κύριε`, `#130 κυρίῳ`, `#192 κύριον`, `#385 ἀδελφός` & `#116 ἀδελφοί` (`brotherly or sisterly` ahead of `brother`), `#390 δοῦλος` (`slavish, servile` ahead of `born slave or bondman`).

| #Index | Rank | Word | Actual DB `S0` | Expected `S0` |
| --- | --- | --- | --- | --- |
| `#007` | R10 | `αὐτοῦ` | `[adv] here, there` | `[pron] masculine/neuter genitive singular of αὐτός` ("of him, his") |
| `#009` | R12 | `ὅτι` | `[conj] subordinating conjunction` | `[conj] that; because` |
| `#010` | R13 | `τῷ` | `[conj] then, thereupon` | `[article] masculine/neuter dative singular of ὁ ("the")` |
| `#016` | R19 | `τῇ` | `[adv] here; there` | `[article] feminine dative singular of ὁ ("the")` |
| `#022` | R27 | `πρός` | `[adv] besides, over and above, thereto, in addition` | `[prep] toward, to, with, against` |
| `#023` | R28 | `ἵνα` | `[conj] subordinating conjunction` | `[conj] in order that, so that, that` |
| `#024` | R29 | `ἐπί` | `[prep] [with genitive]` | `[prep] on, upon, over, at` |
| `#034` | R39 | `διά` | `[prep] [with genitive]` | `[prep] through; because of` |
| `#035` | R40 | `ὡς` | `[adv] the introduction to similes` | `[adv] as, like, just as` |
| `#047` | R53 | `περί` | `[prep] [with genitive]` | `[prep] about, concerning; around` |
| `#048` | R54 | `κατά` | `[prep] [with genitive]` | `[prep] down; against; according to` |
| `#053` | R59 | `μετά` | `[prep] [with genitive]` | `[prep] with, among; after` |
| `#059` | R65 | `κυρίου` | `[adj] masculine/feminine/neuter genitive singular of κῡ́ρῐος` | `[noun] genitive singular of κύριος` ("lord/Lord") |
| `#066` | R73 | `τε` | `[particle] you see; right; well :Template:a discourse particle...` | `[conj] and` (clean of raw `:Template:` markup) |
| `#067` | R74 | `λέγω` | `[verb] to put in order, arrange, gather` | `[verb] to say; to speak; to tell` |
| `#068` | R75 | `ὅς` | `[pron] this` | `[pron] who, which, that` |
| `#073` | R81 | `ὑπό` | `[prep] [with genitive]` | `[prep] under, beneath; by (agent)` |
| `#082` | R91 | `κύριος` | `[adj] main; major; primary; principal` | `[noun] lord; master; ruler; the Lord` |
| `#089` | R98 | `ὑπέρ` | `[prep] [with genitive]` | `[prep] over, above; on behalf of, for` |
| `#094` | R104 | `ἕως` | `[name] Attic form of Ἠώς (Ēṓs)` | `[conj] until, till, while` |
| `#096` | R107 | `οὗ` | `[pron] "of him/her/it", "than him/her/it", etc.` | `[pron] genitive singular of ὅς` / `[adv] where` |
| `#103` | R114 | `παρά` | `[prep] [with genitive]` | `[prep] from; beside, near; alongside` |
| `#115` | R126 | `κύριε` | `[adj] masculine vocative singular of κῡ́ρῐος` | `[noun] vocative singular of κύριος` ("Lord!, sir!") |
| `#116` | R128 | `ἀδελφοί` | `[adj] masculine nominative/vocative plural of ᾰ̓δελφός` | `[noun] nominative/vocative plural of ἀδελφός` ("brothers") |
| `#130` | R143 | `κυρίῳ` | `[adj] masculine/feminine/neuter dative singular of κῡ́ρῐος` | `[noun] dative singular of κύριος` ("to the lord/Lord") |
| `#136` | R151 | `ἀποκρίνομαι` | `[verb] 1sg pres. mediopassive ind. of ἀποκρῑ́νω` (`S0`: "separate") | `[verb] to answer, reply` |
| `#140` | R155 | `εἶ` | `[noun] Old name of the letter ε (epsilon...)` | `[verb] 2sg present active indicative of εἰμί` ("you are") |
| `#156` | R172 | `ὥστε` | `[adv] as` | `[conj] so that, therefore, consequently` |
| `#192` | R215 | `κύριον` | `[adj] inflection of κῡ́ρῐος:` | `[noun] accusative singular of κύριος` ("lord/Lord") |
| `#240` | R271 | `ζωή` | `[adj] feminine nominative/vocative singular of ζωός` (`S1: property`) | `[noun] life` |
| `#265` | R300 | `ἄχρι` | `[adv] to the very bottom, to the uttermost, utterly` | `[prep] until, as far as, up to` |
| `#266` | R302 | `ζωῆς` | `[adj] feminine genitive singular of ζωός` | `[noun] genitive singular of ζωή` ("of life") |
| `#285` | R322 | `βασιλεύς` | `[noun] chief, master` | `[noun] king, monarch, sovereign` |
| `#324` | R364 | `πιλᾶτος` | `[name] A Roman cognomen — famously held by` | `[name] Pontius Pilate (Roman prefect of Judaea)` |
| `#328` | R368 | `εὐαγγέλιον` | `[noun] a reward for good news` | `[noun] good news; gospel` |
| `#369` | R411 | `οὐρανῷ` | `[name] dative singular of Οὐρᾰνός (Ourănós)` | `[noun] dative singular of οὐρανός` ("heaven, sky") |
| `#371` | R413 | `δόξα` | `[noun] expectation` | `[noun] opinion, belief; glory, honor` |
| `#378` | R421 | `ἀνίστημι` | `[verb] active of the present, imperfect, future, and first aorist...` | `[verb] to make to stand up, raise up; to rise` |
| `#385` | R432 | `ἀδελφός` | `[adj] brotherly or sisterly` | `[noun] brother; male sibling` |
| `#390` | R437 | `δοῦλος` | `[adj] slavish, servile, subject` | `[noun] slave, bondman, servant` |
| `#413` | R464 | `ἀποθνῄσκω` | `[verb] strengthened form of θνῄσκω (thnēískō) with the same meaning` | `[verb] to die` |
| `#450` | R512 | `ὥρᾳ` | `[name] dative singular of Ὥρᾱ (Hṓrā)` | `[noun] dative singular of ὥρα` ("hour, season, time") |
| `#464` | R529 | `ποιῶν` | `[det] masculine/feminine/neuter genitive plural of ποιός` | `[verb] contracted pres. active ptcp. of ποιέω` ("doing, making") |
| `#494` | R562 | `ἀγαπητοί` | `[noun] nominative/vocative plural of Ᾰ̓γᾰπητός (Ăgăpētós)` | `[adj] masc. nom/voc plural of ἀγαπητός` ("beloved, dear") |

*Downstream inflection impact*: Valid inflected entries pointing to `#067 λέγω` (`#046 λέγει`, `#074 λέγων`, `#088 λέγοντες`, `#162 ἔλεγον`, `#181 ἔλεγεν`, `#218 λέγουσιν`, `#313 λέγειν`, `#452 λέγετε`) and `#371 δόξα` (`#215 δόξαν`, `#261 δόξης`) inherit `to put in order, arrange, gather` and `expectation` at runtime; additionally `#294 ἀληθείας` and `#431 ἀληθείᾳ` point to `ἀλήθεια` (`S0: not a lie` ahead of `S1: truth`).

---

### 2. Wrong Part of Speech (`wrong_pos`: 4)

Four entries carry `S0.pos = 'name'` on common high-frequency Greek words (three mythological homograph hijacks and one mis-tagged common noun genitive):

| #Index | Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | --- | --- | --- | --- |
| `#094` | R104 | `ἕως` | `name` — `Attic form of Ἠώς (Ēṓs)` | `conj` (`until; till`) |
| `#369` | R411 | `οὐρανῷ` | `name` — `dative singular of Οὐρᾰνός (Ourănós)` | `noun` (`heaven, sky`) |
| `#450` | R512 | `ὥρᾳ` | `name` — `dative singular of Ὥρᾱ (Hṓrā)` | `noun` (`hour, season, time`) |
| `#472` | R538 | `προφήτου` | `name` — `genitive of προφήτης (prophḗtēs)` | `noun` (`prophet`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 0)

**0 issues found** in the 500 sampled entries.

- Every `form-of` target in the 500 sampled entries resolves to an existing `entries` row with senses (`0` orphans, `0` zero-sense targets; `#196 κἀγώ -> καὶ` resolves cleanly via MorphGNT `καὶ -> καί`).
- Every `INFL` surface form in the 500 sampled entries and across all `133` `INFL`-resolved tokens in the raw top 500 resolves to the correct winning lemma because `5,049` NT lemmas carry MorphGNT `entries.rank` and `11,254` supplemental `morphgnt` rows bridge printed grave-accented Koine tokens (`τὸν -> ὁ`, `μὴ -> μή`, `δὲ -> δέ`, `καὶ -> καί`, `τὸ -> ὁ`, `τὴν -> ὁ`, `πρὸς -> πρός`, `ἐπὶ -> ἐπί`, `εἶπαν -> λέγω`, `ἀποκριθεὶς -> ἀποκρίνομαι`).
- *Non-blocking observations*: Three `EXACT` pronoun entries (`#042 σου`, `#055 με`, `#081 σοι`) carry non-winning `self-loop` rows (`alternative,stressed` after `σύ`/`ἐγώ` win at `rank=4`/`7`); four article forms (`#005 τοῦ`, `#010 τῷ`, `#012 οἱ`, `#026 τοῖς`) plus grave `τὸν`/`τοὺς` carry trailing unranked shared-paradigm collisions like `-κτόνος` and `-ς` well below `ὁ` (`rank=1`); and several `EXACT` base lemmas carry spurious incoming `inflections` rows masked by exact lookup (e.g., `#060 θεός -> θεά`, `#124 πῶς -> πούς`, `#356 σίμων -> σῖμος`, `#385 ἀδελφός -> ἀδελφή`, `#393 ὥρα -> ὁράω`, `#440 πόθεν -> πίνω`, `#461 ὄρος -> ὅρος`).

---

### 4. Junk Entry (`junk_entry`: 0)

**0 issues found** in the 500 sampled entries.

All 500 entries are legitimate Ancient/Koine Greek words and proper names, with strong IPA coverage (`489 / 500 = 97.8%`; only `11` sampled entries lack `ipa`: `καθώς`, `ἡμῖν`, `οὐχί`, `ἀληθείας`, `χωρίς`, `λέγειν`, `πάντοτε`, `δαυίδ`, `ἔχειν`, `θαλάσσης`, `ἀρχῆς`).

---

### 5. Encoding Problem (`encoding_problem`: 1)

All 500 sampled `entries.word` keys are clean NFC polytonic Greek with proper precomposed tonos/breathings/subscripts (zero `U+FFFD`, zero `U+1F71`-series oxia drift, zero macrons/breves in keys, zero mojibake, and zero mixed-script homoglyphs in sampled `word`, `ipa`, or `inflections`). **1 sampled entry** contains raw unexpanded Wiktionary template syntax inside `senses.gloss`:

| #Index | Rank | Word | Field & Issue | Expected |
| --- | --- | --- | --- | --- |
| `#066` | R73 | `τε` | `senses.gloss` (`S0`): raw `:Template:a discourse particle...` wiki syntax | Clean plain-text gloss |

*(Per cross-language calibration, **11 entries** with benign `U+2060` `WORD JOINER` slash-wrappers or `U+202C` bidi PDF markers solely inside `entries.etymology`—`#014 μή`, `#068 ὅς`, `#106 σύν`, `#209 ὧδε`, `#250 ἐκεῖνος`, `#267 ἄγγελος`, `#366 ὀπίσω`, `#390 δοῦλος`, `#401 μήτηρ`, `#446 στόμα`, `#475 πῦρ`—are excluded from sample defect counts and recorded in Full-DB Structural & Encoding Health below.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw top-500 resolution**: **500 / 500 (100.0%)** (`367` exact, `133` via `inflections`, `0` fallback, `0` unresolved).
- **Unresolved token breakdown**: `raw_unresolved = 0`, `genuine_missing_estimate = 0`, `agglutinative_or_clitic_estimate = 0`.
- **Why resolution succeeds**: MorphGNT's `5,049` lemma ranks (`entries.rank`) and `11,254` supplemental `morphgnt` rows ensure printed grave-accented NT tokens (`καὶ`, `δὲ`, `τὸ`, `τὸν`, `τὴν`, `μὴ`, `γὰρ`, `πρὸς`, `ἐπὶ`, `διὰ`, `ἀπὸ`, `ἀλλὰ`, `ἢ`, `περὶ`, `κατὰ`, `μετὰ`, `ἐὰν`, `ἐγὼ`, `θεὸς`) resolve directly to the canonical acute-accented lemma rather than losing to unranked shared-paradigm collisions. Runtime elision stripping (`ἀντ'`, `κατ'`, `δι'`, `δ'`, `τ'`, etc.) is handled cleanly in `ReaderApp/api/src/lib/lookup/lang/grc.ts`.

---

## Full-DB Structural & Encoding Health

Across all `66,059` entries, `96,289` senses, `1,946,607` inflections, and `36,502` related forms in `dictionary-grc.db`:

| Check | Count | Notes |
| --- | --- | --- |
| `entries` with `rank IS NOT NULL` | `5,049` | NT MorphGNT lemma ranking active |
| Zero-sense entries / empty gloss / NULL POS | `0` / `0` / `0` | Clean relational integrity |
| Orphaned / zero-sense-target / `table-tags` inflections | `0` / `0` / `0` | Clean target integrity |
| `self_loop_inflections` | `26` | Mostly enclitics (`με`, `σου`, `σοι`, `τοι`) and affixes (`-ινα`, `-ον`, `-ων`) |
| `error_unrecognized_form` / `form` inflections | `12` | `4` `form` rows (`λοπαδο...`, `ὅ⸒τι`) + `8` `αἰσχρήμων` rows (`error-unrecognized-form`) |
| `entries` missing IPA (`NULL` / empty) | `3,877` (`5.87%`) | Low sparsity across `66,059` entries |
| `entries.etymology:control_or_invisible` | `284` | `279` with `U+2060` (`WORD JOINER`), `17` with `U+202C` (`PDF`), plus `U+00AD` |
| `entries.word:control_or_invisible` | `1` | Aristophanes' `λοπαδο­τεμαχο...` (`U+00AD` soft hyphens) |
| `senses.gloss` raw wiki/template markup | `6` | `3` `{{`/`[[` (`ἐπίγνωσις`, `πρόειμι`, `ἐκβήσεσθαι`) + `3` `Template:` (`τε`, `ἐδάφη`, `κήτειοι`) |
| `inflections.form:mixed_script` / `control_or_invisible` | `167` / `5` | Latin homoglyphs in Wiktionary forms (`ὀνόμασιv`, `ἀπoστηθίζω`, `κλεῖτoρος`) + `λοπαδο...` |
| `entries.punct_or_digit_only` / `non_target_script` | `17` / `87` | Greek/epigraphic punctuation (`;`, `·`, `᾽`), combining marks (`◌̀`), Cypriot syllabary (`𐠀𐠰...`) |
| `senses.boilerplate` / `senses.stub_lt2` | `4` / `2` | `ἤν`, `ὁπόταν`, `προηγούμενα`, `παραβλέπω` / `κάθομαι: "—"`, `ἀναβλαστάνω: "—"` |

---

## Actionable Recommendations

1. **Strip Wiktionary header stubs and rank Koine/Classical senses first in `scripts/build-dictionary.ts`**:
   - Filter or demote bare grammatical subheaders (`[with genitive]`, `[with dative]`, `[with accusative]`, `subordinating conjunction`, `the introduction to similes`, `active of the present...`, truncated `A Roman cognomen — famously held by`) so prepositions (`ἐπί`, `διά`, `περί`, `κατά`, `μετά`, `ὑπό`, `ὑπέρ`, `παρά`), conjunctions (`ὅτι`, `ἵνα`, `ὡς`), and verbs (`ἀνίστημι`) open on real English definitions.
   - Add Koine/Classical `leadForms` / sense-reordering rules for high-frequency collisions: `τῷ`/`τῇ` (`article` before `conj`/`adv`), `αὐτοῦ` (`pron` before `adv`), `πρός` (`prep` before `adv`), `τε` (`conj` `and` before `particle`), `εἶ` (`verb` `εἰμί` before letter name), `ζωή`/`ζωῆς` (`noun` `life` before `ζωός`), `ποιῶν` (`verb` `ποιέω` before `ποιός`), `κύριος`/`κυρίου`/`κύριε`/`κυρίῳ`/`κύριον`, `ἀδελφός`/`ἀδελφοί`, `δοῦλος` (`noun` before `adj`), `οὐρανῷ`/`ὥρᾳ`/`ἕως`/`ἀγαπητοί` (`noun`/`conj`/`adj` before mythological/personal names), `προφήτου` (`noun`), `ἀποκρίνομαι` (surface `"to answer, reply"`), and Homeric/Mycenaean-first lemmas (`λέγω`, `ὅς`, `οὗ`, `ὥστε`, `ἄχρι`, `βασιλεύς`, `εὐαγγέλιον`, `δόξα`, `ἀποθνῄσκω`).
2. **Extend `GRAMMATICAL_TAG_WORDS` in `ReaderApp/api/src/lib/lookup/entry.ts`**:
   - Add `unstressed`, `stressed`, `accented`, `paroxytone`, `contracted`, `strengthened`, `attic`, `doric`, `ionic`, `koine`, `medieval` so valid Wiktionary pointer glosses (`εἰμι`, `εἰσιν`, `ἐστε`, `ἐσμεν`, `τινες`, `τινα`, `φῶς`, `γίνεται`) expand automatically at runtime.
3. **Strip encoding/markup noise and shared paradigm affix leaks during dictionary build**:
   - Strip `\p{Cf}` invisible/bidi control characters (`U+2060`, `U+202C`, `U+00AD`) from `etymology`, `word`, and `inflections` (`284` etymologies + `λοπαδο...`).
   - Clean the `6` `senses.gloss` rows with `:Template:` / `[[` / `{{` (`#066 τε`, `ἐπίγνωσις`, `πρόειμι`, `ἐκβήσεσθαι`, `ἐδάφη`, `κήτειοι`), reject mixed Greek+Latin `inflections.inflected_form` rows (`167` rows like `ὀνόμασιv`, `κλεῖτoρος`), and drop affix lemmas (`-κτόνος`, `-ς`, `-εις`) and `self_loop` rows (`26` rows) from `inflections`.
