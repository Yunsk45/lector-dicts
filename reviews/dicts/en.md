# English (`en`) Dictionary Quality Audit

- **Language:** English (`en`)
- **Release tag:** `dict-en-2026-11-24`
- **SHA-256:** `c5b1dcc27a47d852b5b0b1af2b30b4dc7a8de98d48c7b376cd8e4f82fb9c14e3`
- **File size:** 333.47 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** 1,360,417 entries · 1,801,855 senses · 509,211 inflections · 584,363 related forms · 0 ranked entries
- **Sample evaluated:** 500 most frequent distinct resolved entries from `scripts/coverage-corpus-en.txt` (ranks `R1`–`R500`, 100.0% exact matches)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **33 / 500** | Distinct sampled entries with ≥1 defect |
| **Defect rate** | **6.60%** (`6.6%`) | 95% Wilson CI: **[4.74%, 9.12%]** |
| `wrong_or_missing_first_sense` | **29 / 500** (`5.80%`) | Case-folding hijacks, archaic/slang/technical S0, stub/truncated S0 |
| `wrong_pos` | **8 / 500** (`1.60%`) | `character` (`a`, `i`) or `name` (`me`, `go`, `am`, `water`, `oh`, `act`) hijacks |
| `broken_lemma_or_inflection_link` | **4 / 500** (`0.80%`) | Wrong winning `inflections` lemma by `rowid` (`is`, `had`, `did`, `came`) |
| `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-leak, boilerplate-only, or garbage-IPA entries |
| `encoding_problem` | **0 / 500** (`0.00%`) | Zero corruptions in keys/senses/IPA (`2` benign `U+2060` etymology wrappers noted below) |
| **Top-500 raw coverage** | **100.0%** (`500 / 500`) | 500 exact hits, 0 inflection hits, 0 unresolved tokens |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all 500 lines (`#001` `the` through `#500` `street`) of `en-top500.txt`, drawn from `scripts/coverage-corpus-en.txt` (4,887 lowercase alphabetic tokens starting from `the`, after skipping the 35 contraction header examples). Every entry in the sample resolved via `EXACT` lookup in `entries`.
- **Direct DB inspection:** Every entry showing an automated flag or suspicious S0/POS/inflection pattern was queried directly in read-only mode against `dictionary-en.db` (`entries`, all `senses` ordered by `sort_order`, and all outgoing `inflections` ordered by `rowid`).
- **Automated flag calibration:**
  - `FORM_OF_MISSING_TARGET` fired on 6 entries (`#013 on`, `#128 life`, `#148 every`, `#157 better`, `#323 health`, `#488 works`) due to naive regex splitting on `"of ..."` inside normal definitions or compound phrases like `"good and well"`; all 6 were inspected and confirmed valid.
  - `AFFIX_LEMMA_INFL` fired on `#432 fucking` because it has a secondary `alternative` link (`rowid=3193`) to the valid tmetic infix `-fucking-` (`1` sense in DB), while its primary winning inflection row (`rowid=3192`) correctly targets `fuck` (`participle,present`). Verified valid, not defective.
  - `ABBREV_S0` fired on `#179 mr`; since `mr` represents `"Mr."` in lowercase tokenized text, `S0:[noun] Abbreviation of Mister.` is accurate and not defective.
  - Conversely, manual line-by-line review plus SQLite inspection uncovered **17 additional `wrong_or_missing_first_sense` defects** and **4 `broken_lemma_or_inflection_link` defects** (plus `2` benign `U+2060` etymology wrappers) that had no automated flags in `en-top500.txt`.
- **Unflagged POS-order polysemy:** Several high-frequency words open with a common living sense in an earlier alphabetical Wiktionary POS before a more frequent grammatical POS (`#009 for` `[conj] Because.` before `[prep]`, `#013 on` `[adj] active/operating` before `[prep]` at S21, `#025 but` `[prep] except` before `[conj]`, `#070 now` `[adj] Present; current.` before `[adv]`, `#085 over` `[adj] Finished` before `[prep]`, `#087 any` `[adv]` before `[det]`, `#090 back` `[adj]` before `[adv]`/`[noun]`, `#428 saw` `[noun]` tool before past of `see`, `#492 final` `[noun]` exam before `[adj]`). Because their `S0` senses are genuine, common modern English meanings rather than archaic/obscure homographs, they are excluded from defect counts and addressed in recommendations.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 29 / 500)

Twenty-nine entries place a case-folded abbreviation/letter/place name, archaic/obsolete/slang/rare sense, cross-reference stub, or truncated parent gloss at `sort_order=0` ahead of the dominant modern meaning.

| # | Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | --- | --- | --- | --- |
| `#004` | 4 | `of` | `[prep] Expressing distance or motion.` (archaic spatial group header; genitive/partitive buried at S18–S36) | Modern genitive/partitive/associative sense (`belonging to; relating to; made of`) |
| `#005` | 5 | `a` | `[character] The first letter of the English alphabet, called a and written in the Latin script.` (`[article]` at S25) | Indefinite article (`[article]`) |
| `#007` | 7 | `i` | `[character] The ninth letter of the English alphabet, called i and written in the Latin script.` (`[pron]` at S3–S4) | First-person singular subject pronoun (`[pron]`) |
| `#014` | 14 | `with` | `[prep] Against.` (archaic Old English sense ahead of S1 `In the company of...`) | Primary accompaniment/instrument sense (`in the company of; using`) |
| `#036` | 36 | `me` | `[name] Abbreviation of Maine: a state of the United States.` (`[pron]` at S14) | First-person singular object pronoun (`[pron]`) |
| `#051` | 51 | `no` | `[adj] Initialism of normally open.` (`[det]` at S7, `[particle]` at S16) | Negative determiner/particle (`not any; negative reply`) |
| `#071` | 71 | `other` | `[adj] See other (determiner) below.` (boilerplate cross-reference stub) | Substantive sense (`different; distinct; additional`) |
| `#095` | 95 | `go` | `[name] Abbreviation of Gorontalo: a province of Indonesia.` (`[verb]` at S3) | Core motion verb (`[verb] To move...`) |
| `#105` | 105 | `may` | `[verb] To be strong; to have power (over).` (obsolete sense; modal permission/possibility at S3/S5) | Modern modal verb (`to be permitted to; possibly`) |
| `#121` | 121 | `made` | `[noun] A grub or maggot.` (obsolete/dialectal noun homograph ahead of S1 `make` past) | `[verb] simple past and past participle of make` |
| `#149` | 149 | `am` | `[name] Abbreviation of Amazonas: a state of Brazil.` (`[verb]` 1sg present of `be` at S11) | Verb inflection (`first-person singular present indicative of be`) |
| `#161` | 161 | `little` | `[adj] Small, not large, limited, particularly` (truncated nested parent gloss) | Complete gloss (`Small, not large, limited in size/extent/amount`) |
| `#180` | 180 | `without` | `[adv] Outside, externally.` (archaic adverb ahead of S4 `[prep] Not having...`) | Modern preposition (`[prep] Not having; lacking`) |
| `#265` | 265 | `water` | `[name] A hamlet in Manaton parish, Teignbridge district, Devon, England...` (`[noun]` H₂O at S4) | Common noun (`[noun]` clear liquid / H₂O) |
| `#297` | 297 | `thank` | `[noun] singular of thanks (“an expression of appreciation...")` (rare/obsolete singular ahead of S1 `[verb]`) | Primary verb (`[verb] To express appreciation or gratitude toward`) |
| `#336` | 336 | `oh` | `[name] Abbreviation of Ohio: a state of the United States.` (`[intj]` at S7) | Interjection (`[intj] Expression of surprise...`) |
| `#361` | 361 | `guy` | `[noun] An effigy of a man burned on a bonfire on the anniversary of the Gunpowder Plot (5th November).` (S2 `man/boy`, S3 `person`) | Everyday modern noun (`a man, boy, or person`) |
| `#363` | 363 | `office` | `[noun] A ceremonial duty or service, particularly` (truncated; liturgy S0–S8 ahead of workplace at S15–S16) | Modern workplace/authority noun (`room/building for non-manual work`) |
| `#378` | 378 | `taking` | `[adj] Alluring; attractive.` (dated adjective S0–S1 ahead of S6 `present participle and gerund of take`) | `[verb] present participle and gerund of take` |
| `#386` | 386 | `john` | `[noun] A prostitute's client.` (slang S0–S2 and `male mule` S3 ahead of S4 `[name]` given name) | Proper given name (`[name] John`) |
| `#394` | 394 | `needs` | `[adv] Either directly or indirectly preceded or followed by an auxiliary verb, often must: of necessity or need; necessarily...` (ahead of S1 `plural of need`, S2 3sg verb) | Plural noun (`plural of need`) or 3sg verb (`third-person singular simple present indicative of need`) |
| `#396` | 396 | `playing` | `[noun] An occasion on which something, such as a song or show, is played.` (rare noun ahead of S1 participle) | `[verb] present participle and gerund of play` |
| `#401` | 401 | `york` | `[verb] to bowl a yorker at a batsman, especially to get a batsman out in this way.` (S1 `To vomit.`, placename at S2+) | Proper noun placename (`[name]` York / New York) |
| `#441` | 441 | `taken` | `[adj] Infatuated; fond of or attracted to.` (dated idiom ahead of S2 `past participle of take`) | `[verb] past participle of take` |
| `#449` | 449 | `soon` | `[adj] Short in length of time from the present.` (archaic adjective S0–S2 ahead of S3–S4 `[adv]`) | Modern adverb (`[adv] Within a short time; shortly`) |
| `#463` | 463 | `act` | `[name] Initialism of the Australian Capital Territory: a federal territory of Australia.` (`[noun]` at S6, `[verb]` at S21) | Common noun/verb (`Something done, a deed` / `To do something`) |
| `#471` | 471 | `media` | `[noun] The middle layer of the wall of a blood vessel or lymph vessel...` (rare Latin homographs S0–S4; mass media at S7–S10) | `plural of medium` / mass communication media |
| `#481` | 481 | `non` | `[adv] Obsolete form of none.` (ahead of S1 negative adverb/prefix) | Modern negative prefix/adverb sense (`Used to negate or invert...`) |
| `#496` | 496 | `list` | `[noun] A strip of fabric, especially from the edge of a piece of cloth.` (textile selvage S0–S1 ahead of S2 compilation/enumeration) | Modern noun (`a compilation or enumeration of items`) |

### 2. Wrong Part of Speech (`wrong_pos`: 8 / 500)

All 8 `wrong_pos` defects stem from uppercase/Title-case or letter-name Wiktionary entries (`character` or `name`) sorting ahead of lowercase function/content words when `foldKey()` lowercases headwords during build. Zero entries have `NULL`, empty, or invalid POS tags.

| # | Rank | Word | Actual (`S0.pos` + `S0.gloss`) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#005` | 5 | `a` | `[character]` (`The first letter of the English alphabet...`) | `article` |
| `#007` | 7 | `i` | `[character]` (`The ninth letter of the English alphabet...`) | `pron` |
| `#036` | 36 | `me` | `[name]` (`Abbreviation of Maine...`) | `pron` |
| `#095` | 95 | `go` | `[name]` (`Abbreviation of Gorontalo...`) | `verb` |
| `#149` | 149 | `am` | `[name]` (`Abbreviation of Amazonas...`) | `verb` |
| `#265` | 265 | `water` | `[name]` (`A hamlet in Manaton parish, Devon...`) | `noun` |
| `#336` | 336 | `oh` | `[name]` (`Abbreviation of Ohio...`) | `intj` |
| `#463` | 463 | `act` | `[name]` (`Initialism of the Australian Capital Territory...`) | `noun` / `verb` |

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 4 / 500)

Because `entries.rank` is `NULL` across the entire database, `selectInflectionLemma` (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`) resolves collisions solely by `inflections.rowid`. On 4 core inflected verb forms, an unrelated/wrong lemma precedes the true lemma:

| # | Rank | Word | Actual (Winning `inflections` row) | Expected |
| --- | --- | --- | --- | --- |
| `#008` | 8 | `is` | `rowid=1425 -> i (plural)` (`[character] The ninth letter of the English alphabet...`) ahead of `be` (`rowid=1426`) | `be` (`present,singular,third-person`) |
| `#054` | 54 | `had` | `rowid=8318 -> got (past,suppletive)` (`[verb] Expressing obligation; used with have.`) ahead of `have` (`rowid=8319`) | `have` (`participle,past`) |
| `#109` | 109 | `did` | `rowid=1137 -> de (past)` (`[noun] The name of the Cyrillic script letter Д / д.`) ahead of `do` (`rowid=1138`) | `do` (`past`) |
| `#275` | 275 | `came` | `rowid=1684 -> cum (past)` (`[prep]` / `Semen.`) ahead of `come` (`rowid=1685`) | `come` (`past`) |

*(Note: 18 non-inflected headwords also carry noisy incoming `alternative`/`canonical` `inflections` rows from unrelated pages—for example `#456 form -> ad. (past)`, `#199 someone -> i am (canonical)`, `#029 we -> ah (plural)`, `#013 on` / `#024 by` / `#100 much` / `#132 great` / `#192 keep` / `#195 put -> set store by (alternative)`—but exact lookup wins for those headwords.)*

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a legitimate English word with valid English senses and non-garbage IPA.

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries for real corruptions across `entries.word`, `entries.ipa`, `senses.gloss`, or `inflections`. *(Two sampled entries—`#055 their` and `#454 check`—contain benign `U+2060` WORD JOINER slash-wrappers around `/⁠...⁠/` IPA inside `entries.etymology` emitted by Wiktionary's `{{etymon}}` templates, along with concatenated tree tokens `þeirader.` / `šāhbor.`; per cross-language calibration these are documented in Full-DB Structural & Encoding Health below rather than counted as sample entry defects.)*

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-en.txt` (4,887 tokens evaluated from `the` onward).
- **Raw top-500 coverage:** **100.0%** (`500 / 500` resolved, **0 unresolved**).
- **Resolution breakdown:** 500 `EXACT` headword hits, 0 `INFL` hits, 0 fallback hits.
- **Note:** `extract.ts` evaluates tokens from `the` onward (the 35 contractions at the top of `coverage-corpus-en.txt` such as `don't` and `i'm` are excluded from the rank 1..500 count).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all 1,360,417 entries).
- **Relational integrity:** `0` zero-sense entries, `0` empty glosses, `0` null POS rows, `0` orphaned inflections, `0` inflections pointing to zero-sense entries, and `0` self-loop inflections.
- **Inflection tag health:** `0` `table-tags`/`inflection-template` rows, `1` bare `form`-tagged row, `98` `error-unknown-tag` rows (e.g. `#424 data -> datum`), and `258` `canonical` rows (including `#199 someone -> i am`).
- **Full-DB encoding scan:**
  - `entries.etymology:control_or_invisible`: `234` rows (`U+2060` in etymology trees, including `their`, `check`, `armenia`, `china`, `earth`)
  - `senses.gloss:wiki_markup`: `77` rows (unclosed/malformed `[[...]]` or `{{...}}`, e.g. `transient`, `elohim`, `pendice`, `netcast`)
  - `entries.etymology:wiki_markup`: `6` rows; `entries.etymology:html`: `4` rows; `entries.etymology:pua_or_idc`: `1` row
  - `senses.gloss:html`: `3` rows; `senses.gloss:control_or_invisible`: `2` rows (`U+00AD` soft hyphen in `angstrom`; `ardashir`); `senses.gloss:pua_or_idc`: `2` rows (legitimate IDC examples in `tx` and `ideographic description sequence`)
  - `inflections.form:control_or_invisible`: `2` rows (soft hyphens `U+00AD`)
- **Full-DB junk scan:** `10,270` `entries.non_target_script` (abbreviations with periods/slashes such as `a.m.`, `i.e.`, `w/`, and entries with digits), `702` `entries.punct_or_digit_only` (`0`–`8`, Braille glyphs), `50` `senses.boilerplate` (`See ...` / `Deprecated`), and `20` `senses.stub_lt2` (single-punctuation glosses like `matsu: "."`, `skinbound: "."`).
- **IPA citation anomalies observed in top 500:** Despite `preferCitationIpa: true` (`pickEnglishCitationIpa`), untagged historical/dialectal IPA strings (`soundTier = 5 >= MIN_STRONG_CITATION_SOUND_TIER = 4`) win and lock out US/UK citation IPAs on core words: `#002 to` ships `/t̪oː/`, `#017 be` ships `/beɪ/`, `#027 my` ships `/mɪ/`, `#030 an` ships `[ˈeən]`, and `#156 always` ships `/ˈɔ(l).wis/`, while `#179 mr` has `NULL` IPA.

---

## Actionable Recommendations

1. **Prevent uppercase/Title-case record hijacks during English build:** In `scripts/build-dictionary.ts`, rank merged `senses` (or sort input records per folded key) so lowercase lexical records precede ALL-CAPS initialisms (`ME`, `NO`, `GO`, `AM`, `OH`, `ACT`), Title-case place names (`Water`, `York`), and `character`/`symbol` records (`A`, `I`).
2. **Demote obsolete/archaic/slang/cross-ref senses and strip truncated parent headers:**
   - Filter or sink senses tagged `obsolete`, `archaic`, `dated`, `rare`, `dialectal`, or `slang` (`made`, `may`, `with`, `without`, `thank`, `taking`, `john`, `needs`, `soon`, `non`, `list`) and cross-reference stubs (`^See .+ below\.$`, as in `other`) below modern standard senses.
   - Avoid emitting truncated Wiktionary nested parent glosses ending in `:` or `, particularly` (`little`, `office`) ahead of complete child definitions (or merge parent + child into a complete gloss).
3. **Populate `entries.rank` and clean noisy `inflections` extraction:**
   - Populate `entries.rank` from `scripts/coverage-corpus-en.txt` (top 5,000+ words) so `selectInflectionLemma` prefers `be`, `have`, `do`, `come` over `i`, `got`, `de`, `cum` (`is`, `had`, `did`, `came`).
   - Filter out `canonical` form rows (`258` rows like `someone -> i am`), malformed non-morphological rows (`form -> ad.`), and multi-word idiom token leaks (`set store by`) in `scripts/lib/dict-forms.ts`.
4. **Fix `pickEnglishCitationIpa` untagged-IPA tie-break:** In `scripts/lib/dict-ipa.ts`, prevent untagged dialectal/historical sounds (`soundTier = 5`) from outranking or blocking explicit `US`/`UK` citation IPAs (`to` `/t̪oː/`, `be` `/beɪ/`, `my` `/mɪ/`).
5. **Strip `U+2060`, `U+00AD`, and leftover wiki markup at build time:** Strip invisible `U+2060` (WORD JOINER) and `U+00AD` (soft hyphen) from `etymology`, `senses`, and `inflections`, add spacing normalization for concatenated etymology-tree tokens, and clean the 77 malformed `[[...]]` / `{{...}}` glosses.
