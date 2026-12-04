# French (`fr`) Dictionary Quality Audit

- **Release tag:** `dict-fr-2026-11-13b`
- **SHA-256:** `f609be1d474219190b0e8f3d9003a5db9c8412f7255004e9a0fec99ba3198424`
- **SQLite DB size:** 100.32 MB (`387,408` entries, `492,244` senses, `377,068` inflections, `31,720` related forms)
- **Source:** Wiktionary (English edition) via kaikki.org (`kaikki.org-dictionary-French.jsonl`, dump `2026-10-30`, CC BY-SA 4.0)
- **Audit date:** 2026-12-04
- **Audit verdict:** **Strong structural/encoding baseline, elevated high-frequency sense-ordering defects (6.20%)** — `99.4%` raw top-500 coverage with zero junk entries or encoding errors in the 500-entry sample, but `31 / 500` entries have defects dominated by unranked Wiktionary `S0` homograph hijacks on core French function words (`à`, `est`, `a`, `pas`, `ce`, `ne`, `se`, `son`, `y`, `si`, `sa`, `été`, `va`, `dit`, `ma`, `as`, `eu`, `pendant`), archaic/idiomatic `S0` overrides (`question`, `partir`, `parti`, `donné`, `plutôt`, `époque`), one unparsed audio template (`dès`), one factually wrong letter ordinal (`p`), and two inflection tie-break failures (`peut`, `tes`).

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Sample size** | `500` | Distinct dictionary entries sampled from `scripts/coverage-corpus-fr.txt` (cutoff rank 503) |
| **Unique defective entries** | `31 / 500` | 29 `wrong_or_missing_first_sense` (7 also `wrong_pos`) + 2 `broken_lemma_or_inflection_link` |
| **Sample error rate** | `6.20%` (`6.2%`) | Exact proportion `31 / 500` |
| **95% Wilson CI** | `[4.40%, 8.67%]` | Two-sided Wilson score interval (`z = 1.96`, `n = 500`; `[4.4%, 8.7%]`) |
| **1. `wrong_or_missing_first_sense`** | `29 / 500` | Letter names, initialisms/abbreviations, minor/archaic homographs, 1 template leak (`dès`), 1 wrong ordinal (`p`) |
| **2. `wrong_pos`** | `7 / 500` | `S0.pos` is non-lexical (`character`: `à`, `a`, `y`; `name`: `ce`, `si`, `eu`) or mis-tagged (`prep` on `ma` abbreviation) |
| **3. `broken_lemma_or_inflection_link`** | `2 / 500` | `peut` -> `put` (`alternative,obsolete`) and `tes` -> `tan` (`pulped oak bark`) win `inflections` tie-breaks |
| **4. `junk_entry`** | `0 / 500` | 0 non-word artifacts, placeholders, or foreign-section leaks in sample (`dès` S0 template leak counted under #1) |
| **5. `encoding_problem`** | `0 / 500` | 0 U+FFFD, mojibake, raw markup, HTML entities, stray control/invisible chars, or non-NFC keys in sample |
| **Top-500 raw coverage** | `497 / 500` (`99.4%`) | All `497` resolved via `EXACT`; 2 misses are English corpus leaks (`the`, `in`), 1 is missing dotless `etc` (`etc.` exists) |

---

## Methodology & Sampling Notes

- **Sampling:** All `500` entries (`#001`–`#500`) were drawn sequentially by exact lookup against `scripts/coverage-corpus-fr.txt` (4,972 tokens from `wordfreq-fr`, alpha-filtered to `[a-zàâæçèéêëîïôûùüÿœ]+`), skipping the 3 unresolved tokens (`the` at R364, `etc` at R404, `in` at R451) to reach 500 unique entries at cutoff rank `503`.
- **Manual & SQLite inspection:** Every line `#001`–`#500` of `/tmp/lector-dict-audit/bundles/fr-top500.txt` was inspected directly, and all multi-POS entries, form-of targets, outgoing `inflections` rows (ordered by `(e.rank IS NULL), e.rank, i.rowid`), `related_forms`, IPAs, and suspicious `S0` glosses were verified via read-only queries on `dictionary-fr.db`.
- **Calibration safeguards applied (`FLAGS` used as hints only):**
  - **`wordfreq` apostrophe-stripping tokenization artifacts (`d`, `j`, `l`, `m`, `n`, `s`, `qu`, `t`, plus `c`):** Because `wordfreq-fr` splits on apostrophes (`l'`, `d'`, `c'`, `qu'`, `j'`, `n'`, `s'`, `t'`, `m'`), the alpha-only corpus places bare single-letter tokens `#005 l`, `#011 d`, `#023 c`, `#027 qu`, `#033 j`, `#034 n`, `#038 s`, `#062 t`, and `#063 m` in the top 100. All nine canonical elided French forms (`l'`, `d'`, `c'`, `qu'`, `j'`, `n'`, `s'`, `t'`, `m'`) exist as separate entries in `dictionary-fr.db` with accurate apostrophe-bearing definitions, and the bare keys genuinely represent the French alphabet letters (or `qu` -> `ku` variant). They are **not** penalized as defects. (Likewise `#369 i`, `#397 h`, and `#402 e` reflect corpus numerals/hour notations/hyphen splits such as `18h`, `3e`, `e-mail`, not omitted standalone French words; `#357 p` is flagged solely for its factually wrong `S0` letter ordinal.)
  - **Bare keys that ARE real standalone French words:** Unlike the apostrophe-stripped fragments above, `#006 à`, `#008 est`, `#014 a`, `#025 ce`, `#030 ne`, `#036 se`, `#043 y`, `#046 si`, `#057 sa`, `#093 ma`, and `#159 eu` are high-frequency standalone French words whose `S0` is hijacked by a letter name, abbreviation, initialism, or minor homograph. These **are** flagged.
  - **`DANGLING_COLON` false positives (`14` flagged):** Entries such as `#185 fais`, `#200 veux`, `#223 pense`, `#233 aime`, `#246 trouve`, `#259 dis`, `#289 vois`, `#316 donne`, `#323 crois`, `#364 arrive`, `#415 semble`, `#428 unis`, `#448 importe`, and `#490 faites` (as well as unflagged `#050 nous` and `#446 chambre`) use multi-row Wiktionary headers (`"inflection of faire:"`) immediately followed by `S1`/`S2` grammatical tag rows and are valid.
  - **`FORM_OF_MISSING_TARGET` false positives (`3` flagged):** `#017 du` (`de + le`), `#024 au` (`à + le`), and `#058 aux` (`à + les`) are valid multi-word contraction glosses whose constituent morphemes exist in `dictionary-fr.db`.
  - **Valid proper nouns & close polysemy:** `#097 france`, `#151 paris`, `#367 europe`, `#414 québec` are legitimate proper-noun top-500 entries, and high-frequency polysemous words (`#049 fait`, `#053 bien`, `#182 mort`, `#218 droit`, `#245 société`, `#265 jean`, `#295 rapport`, `#314 accord`, `#349 tour`, `#350 vue`, `#362 or`, `#377 mise`, `#378 plan`, `#443 simple`) were not penalized.

---

## Findings by Category

### 1. `wrong_or_missing_first_sense` — `29` issues found

Twenty-nine of the 500 entries fail at `sort_order = 0`. Because `ranked_entries = 0` (`sensesRanked = false`), `dictionary-fr.db` preserves raw English Wiktionary etymology and alphabetical POS ordering: letter definitions (`à`, `a`, `y`), initialisms/abbreviations (`ce`, `ne`, `se`, `si`, `sa`, `va`, `ma`, `eu`), minor homographs (`est`, `pas`, `son`, `été`, `dit`, `as`, `pendant`, `fut`, `aura`, `nationale`), and archaic/historical/slang senses (`question`, `partir`, `parti`, `plutôt`, `donné`, `époque`) displace the dominant modern French meaning—alongside one unparsed Wiktionary audio template leak (`#296 dès`) and one factually incorrect letter ordinal (`#357 p`).

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#006` | `6` | `à` | `[character] A with grave accent, a letter used in French mostly to distinguish some homographs and in transliteration.` | `[prep]` 'to, at, in, on' (currently `S1`–`S16`) |
| `#008` | `8` | `est` | `[adj] east` (`S1 [noun] east`) | `[verb]` 3sg present indicative of `être` ('is', currently `S2`) |
| `#014` | `14` | `a` | `[character] The first letter of the French alphabet, written in the Latin script.` | `[verb]` 3sg present indicative of `avoir` ('has', currently `S3`) |
| `#015` | `15` | `pas` | `[noun] step, pace, footstep` (`S1` strait/pass, `S2` screw pitch) | `[adv]` negation adverb ('not', currently `S3`) |
| `#025` | `25` | `ce` | `[name] EC (European Community)` (`ipa=/se.ø/`) | `[det]` 'this, that'; `[pron]` 'it, this, that' (currently `S3`–`S6`, `ipa=/sə/`) |
| `#030` | `30` | `ne` | `[noun] abbreviation of nord-est; NE` (`ipa=/nɔ.ʁɛst/`) | `[particle]` 'not' (negator particle, currently `S2`–`S5`, `ipa=/nə/`) |
| `#036` | `36` | `se` | `[noun] abbreviation of sud-est; SE` | `[pron]` third-person reflexive/reciprocal pronoun (currently `S1`–`S8`) |
| `#042` | `42` | `son` | `[noun] sound` (`S1` piece of music) | `[det]` 'his, her, their, its' (currently `S2`) |
| `#043` | `43` | `y` | `[character] a letter in the French alphabet, after x and before z` (`ipa=/i.ɡʁɛk/`) | `[pron]` 'there' / pronoun replacing `à`-phrases (currently `S1`–`S8`, `ipa=/i/`) |
| `#046` | `46` | `si` | `[name] initialism of Système international: SI` (`ipa=/ɛ.si/`) | `[conj]` 'if, whether'; `[intj]` 'yes'; `[adv]` 'so' (currently `S1`–`S7`, `ipa=/si/`) |
| `#057` | `57` | `sa` | `[noun] initialism of société anonyme (Incorporated (Inc.)) (Limited liability company (Ltd.))` | `[det]` 'his, her, its, their, one's' (currently `S1`) |
| `#065` | `65` | `été` | `[noun] summer` | `[verb]` past participle of `être` ('been', currently `S1`) |
| `#084` | `84` | `va` | `[noun] "version anglaise" — English-language version (EV); a film dubbed in English` | `[verb]` inflection of `aller`: 3sg present indicative / 2sg imperative ('goes / go', currently `S1`–`S3`) |
| `#092` | `92` | `dit` | `[noun] a sentence, saying or maxim` (`S1` medieval tale) | `[verb]` past participle / 3sg present indicative of `dire` ('said / says', currently `S2`, `S4`) |
| `#093` | `93` | `ma` | `[prep] abbreviation of meilleur avant (“best before”): BB` | `[det]` feminine singular of `mon` ('my', currently `S1`) |
| `#132` | `132` | `as` | `[noun] ace (card of value 1)` (`S1` ace, `S2` Roman coin) | `[verb]` 2sg present indicative of `avoir` ('you have', currently `S3`) |
| `#159` | `159` | `eu` | `[name] initialism of États-Unis (= United States): a country in North America: US` | `[verb]` past participle of `avoir` ('had', currently `S1`) |
| `#165` | `165` | `pendant` | `[verb] present participle of pendre` ('hanging', `S1 [adj] hanging`) | `[prep]` 'during, throughout, for the duration of' (currently `S2`) |
| `#251` | `251` | `question` | `[noun] question (interrogation by torture)` | `[noun]` 'question (sentence asking for information)' / 'issue, matter' (currently `S1`–`S2`) |
| `#267` | `267` | `partir` | `[verb] to share, to share out, to divide` | `[verb]` 'to go away, leave, depart' (currently `S1`) |
| `#292` | `292` | `parti` | `[adj] divided into two equal parts vertically, per pale; said of an escutcheon` (`S1` drunk) | `[noun]` 'party' / `[verb]` past participle of `partir` ('left', currently `S2`, `S5`) |
| `#296` | `296` | `dès` | `[prep] Audio (France (Vosges)): (file)` | `[prep]` 'from […] onward; starting from; as early as, as soon as' (currently `S1`) |
| `#303` | `303` | `fut` | `[noun] post-1990 spelling of fût` ('cask/barrel') | `[verb]` 3sg past historic of `être` ('was', currently `S1`) |
| `#353` | `353` | `aura` | `[noun] aura` | `[verb]` 3sg future indicative of `avoir` ('will have', currently `S1`) |
| `#357` | `357` | `p` | `[character] The fifteenth letter of the French alphabet, written in the Latin script.` | `[character]` 'The sixteenth letter of the French alphabet' (currently `S1`; 15th is `O`) |
| `#363` | `363` | `plutôt` | `[adv] earlier, sooner` | `[adv]` 'rather, instead; quite/fairly' (currently `S1`–`S3`; `plus tôt` means 'sooner') |
| `#401` | `402` | `donné` | `[adj] affordable, cheap` (`S1` viable, achievable) | `[verb]` past participle of `donner` ('given', currently `S2`) |
| `#471` | `474` | `époque` | `[adj] vintage` | `[noun]` 'epoch, era, time period' (currently `S1`–`S2`) |
| `#494` | `497` | `nationale` | `[noun] a french National Highway` | `[adj]` feminine singular of `national` (currently `S1`; also note lowercase `french`) |

*(Downstream impact: `#055 cette` and `#074 ces` link to `ce`, and `#067 ses` and `#057 sa` link to `son`, so `S0` hijacks on `ce` and `son` also degrade inflection-lemma previews for those determiners. Similarly, `#025 ce`, `#030 ne`, and `#046 si` carry the IPA of the hijacking acronym/abbreviation `/se.ø/`, `/nɔ.ʁɛst/`, `/ɛ.si/` instead of `/sə/`, `/nə/`, `/si/`.)*

### 2. `wrong_pos` — `7` issues found

Seven top-500 entries have a non-lexical `S0.pos` (`character`, `name`) overriding a core French function or verb form, or a POS tag that directly contradicts `S0.gloss` (`#093 ma` tagging a packaging-label abbreviation as `prep`). *(In addition, 17 entries under category 1 carry valid lexical POS tags matching a minor/abbreviation `S0` homograph—such as `noun` abbreviations on `ne`, `se`, `sa`, `va`, or `noun`/`adj`/`verb` on `est`, `pas`, `son`, `été`, `dit`, `as`, `pendant`, `parti`, `fut`, `aura`, `donné`, `époque`, `nationale`—and are counted only under category 1 per the POS rubric.)*

| #Index | Corpus Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#006` | `6` | `à` | `character` (`A with grave accent...`) | `prep` |
| `#014` | `14` | `a` | `character` (`The first letter of the French alphabet...`) | `verb` |
| `#025` | `25` | `ce` | `name` (`EC (European Community)`) | `det` / `pron` |
| `#043` | `43` | `y` | `character` (`a letter in the French alphabet...`) | `pron` |
| `#046` | `46` | `si` | `name` (`initialism of Système international: SI`) | `conj` / `adv` / `intj` |
| `#093` | `93` | `ma` | `prep` (`abbreviation of meilleur avant (“best before”): BB`) | `det` |
| `#159` | `159` | `eu` | `name` (`initialism of États-Unis...`) | `verb` |

### 3. `broken_lemma_or_inflection_link` — `2` issues found

All `500` sampled entries have zero orphaned `inflections` rows, zero zero-sense targets, and valid form-of targets (aside from multi-word contraction glosses like `de + le`). However, because `entries.rank` is `NULL` across the entire database, `inflections` candidate resolution (`ORDER BY (e.rank IS NULL), e.rank, i.rowid`) falls back to insertion/alphabetical order and picks a wrong or obsolete lemma first for **two** inflected surface forms in the top 500:

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma (`rowid 2`) |
| --- | --- | --- | --- | --- |
| `#070` | `70` | `peut` | `put` (`alternative,obsolete` -> `[verb] third-person singular past historic of pouvoir`) | `pouvoir` (`[verb] can, to be able to`) |
| `#288` | `288` | `tes` | `tan` (`plural` -> `[noun] pulped oak bark used in the tanning process`; `S1` dialectal `det` 'your') | `ton` (`[det] your`) |

*(Note: At runtime, `peut` and `tes` resolve via `EXACT` match in `entries` with accurate `S0` glosses, masking the `inflections` tie-break inversion during surface lookup; however, the `inflections` index itself resolves `peut -> put` and `tes -> tan` first. Non-inflected base lemmas also carry noisy `alternative` surname/abbreviation `inflections` rows noted under Structural Health below.)*

### 4. `junk_entry` — `0` issues found

`0 issues found` in the 500 sampled entries. Every sampled key corresponds to a real French word, valid abbreviation/name, or `wordfreq` letter token (`l`, `d`, `c`, `qu`, `j`, `n`, `s`, `t`, `m`, `p`, `i`, `h`, `e`), with zero placeholder-only or foreign-section entries. *(The single `Audio (France (Vosges)): (file)` template leak at `#296 dès` `S0` sits alongside valid `S1` `'from […] onward'` and is counted under category 1.)*

### 5. `encoding_problem` — `0` issues found

`0 issues found` in the 500 sampled entries. All `500` sampled headwords are NFC UTF-8, and no sampled `word`, `ipa`, `etymology`, `senses.pos`, `senses.gloss`, or `inflections` field contains `U+FFFD`, mojibake, unescaped HTML entities, raw wiki markup, or stray control/invisible characters. *(See Structural Health for 14 `U+2060` Word Joiner etymologies outside the top 500 and footnote digits in pronoun `related_forms`.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Raw top-500 coverage:** `497 / 500` (**`99.4%`**), all `497` resolved via **`EXACT`** headword hits (`0` via `INFL` or fallback).
- **Unresolved tokens (`3`):**
  - Rank `364`: `the` — English definite article leaking into `wordfreq-fr` web/subtitle counts.
  - Rank `404`: `etc` — `dictionary-fr.db` stores punctuated `etc.` (`[adv] et cetera (and so on)`), so stripping periods in the corpus leaves bare `etc` unresolved (`1` punctuation-normalization gap).
  - Rank `451`: `in` — English preposition leaking into `wordfreq-fr` (only prefix `in-` exists in the French DB).
- **Estimates:** `raw_unresolved = 3`, `genuine_missing_estimate = 1` (dotless `etc` alias for `etc.`), `agglutinative_or_clitic_estimate = 0` (all apostrophe-elided clitics `l'`, `d'`, `c'`, `j'`, `m'`, `n'`, `s'`, `t'`, `qu'` are present as headwords).
- **IPA coverage in sample:** `496 / 500` (`99.2%`) have IPA; `4` entries lack IPA (`#415 semble`, `#464 membres`, `#469 services`, `#493 millions`). Note also `#025 ce`, `#030 ne`, `#046 si`, and `#265 jean` (`/dʒin/`) store the pronunciation of only one homograph.

---

## Full-DB Structural & Encoding Health

- **Referential & schema integrity (`387,408` entries, `492,244` senses, `377,068` inflections, `31,720` related forms):**
  - `0` zero-sense entries, `0` empty gloss senses, and `0` NULL/empty POS senses
  - `0` orphaned inflections, `0` inflections pointing to zero-sense entries, and `0` self-loop inflections
  - `14,758` `table-tags` / `inflection-template` rows in `inflections` (harmless metadata filtered at query time); `0` `error-unrecognized-form` / `form` rows
  - `ranked_entries`: `0` (`entries.rank` is `NULL` across the entire DB; `hasLemmaVariants = false`, `hasSourceWord = false`, `sensesRanked = false`)
  - **IPA sparsity outside top 500:** `267,589 / 387,408` (`69.07%`) entries across the full DB have NULL/empty `ipa` (largely conjugated/inflected entries).
- **Full-DB encoding & markup anomalies (`0` in top-500 sample):**
  - `entries.etymology:control_or_invisible` (`14` entries, e.g., `perse`, `pars`, `échec`, `canne`, `turc`, `anaïs`): invisible `U+2060` (Word Joiner) wrapping `/⁠...⁠/` transcriptions in wiktextract etymologies.
  - `senses` template leak (`1` sense in entire DB): `#296 dès` (`sort_order = 0`) is the sole `Audio (...): (file)` leak across all `492,244` senses.
  - `related_forms` table-extraction artifacts: `157` rows carry trailing Wiktionary footnote digits on pronouns/determiners (e.g., `il2`, `on3`, `ce4`, `s’5`, `vous-même6`, `ils7`, `mon1`, `votre2`, affecting `16` top-500 pronoun entries), `19` rows have placeholder `related_word = '—'`, and `2` entries carry bracketed sense indices (`siège -> [2]: assiéger`, `angine -> [1]: pharyngite`).
- **Full-DB junk / extraction noise (`0` in top-500 sample):**
  - `entries.punct_or_digit_only` (`142` entries): standalone numbers, symbols, and Braille characters (`2`, `&`, `404`, `⠁`, `⠷`).
  - `entries.non_target_script` (`536` entries): mostly valid Latin abbreviations with periods or digits (`a.m.`, `i.e.`, `etc.`, `4x4`, `n.b.`) and punctuated multi-word phrases (`bien perdu, bien connu`).
  - `senses.boilerplate` (`17` flagged): `14` are legitimate `"see you ..."` / `"deprecated"` translations (`à bientôt`, `à demain`, `obsolète`), while `3` are bare cross-references (`ci: see -ci`, `mienne: see Mienne-le-Chatel`, `galipote: see courir la galipote`).
  - `senses.stub_lt2` (`21` senses): `1`-character glosses (`je: "I"`, `g: "g"`, and Braille digits `⠡: "1"`).
  - **Spurious `alternative` / `multiword-construction` `inflections` rows:** `9,827` `alternative` rows and `276` `multiword-construction` rows populate `inflections` with reverse surname/abbreviation/auxiliary artifacts—affecting top-500 base lemmas such as `ne -> neuchâtel / n.-é.`, `grand -> legrand`, `ville -> deville`, `bas -> dubas`, `amour -> lamour`, `pierre -> lapierre`, `avoir -> passer / partir / tomber`, and `ayant -> absenter`.

---

## Actionable Recommendations

1. **Populate `entries.rank` from French corpus frequencies and reorder `senses` (fixes 28–30 of 31 defects):**
   - Rank `[character]`, `[name]`, `abbreviation of`, `initialism of`, `post-1990 spelling`, heraldry/slang, and archaic senses below core grammatical POS tags (`prep`, `det`, `pron`, `conj`, `article`, `particle`, `adv`, `verb`)—fixing top-100 hijacks (`à`, `est`, `a`, `pas`, `ce`, `ne`, `se`, `son`, `y`, `si`, `sa`, `été`, `va`, `dit`, `ma`) as well as `as`, `eu`, `pendant`, `question`, `partir`, `parti`, `fut`, `aura`, `plutôt`, `donné`, `époque`, and `nationale`.
   - Recompute entry-level `ipa` from the winning/primary sense block so `ce`, `ne`, and `si` do not expose `/se.ø/`, `/nɔ.ʁɛst/`, and `/ɛ.si/`.
2. **Filter Wiktionary extraction leaks at build time:**
   - Strip `Audio (...): (file)` senses during `kaikki` ingestion (eliminating the `S0` leak on `#296 dès`) and fix/override `#357 p` `S0` (`"fifteenth"` -> `"sixteenth"`).
   - Strip `U+2060` Word Joiners from `etymology`, drop `related_forms` rows equal to `'—'` or matching `^[a-zàâæçèéêëîïôûùüÿœ’'-]+[0-9]+$` / `^\[\d+\]:`, and normalize trailing periods on abbreviation lookups (`etc` -> `etc.`).
3. **Clean `inflections` candidate ranking and filtering:**
   - Populating `entries.rank` immediately fixes `#288 tes` (`ton` outranking `tan`) and `#070 peut` (`pouvoir` outranking obsolete `put`).
   - Exclude `alternative`, `obsolete`, and `multiword-construction` rows (or surname `[name]` lemmas when non-`name` entries exist) from primary `inflections` resolution so base lemmas (`ne`, `grand`, `ville`, `bas`, `amour`, `pierre`, `avoir`, `ayant`) do not carry spurious links.
