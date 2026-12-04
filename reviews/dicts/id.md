# Indonesian (`id`) Dictionary Quality Audit

- **Language:** Indonesian (`id`)
- **Release tag:** `dict-id-2026-11-13`
- **SHA-256:** `dfb68e21dc32b4b932de759e16ffff6b4c33d3edd98d461b9ed6ec5bdf43514d`
- **File size:** `12.38 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Indonesian.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `34,999` entries · `59,570` senses · `29,637` inflections · `36,055` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-id.txt` (cutoff rank `R509`; all `500` resolved via `EXACT` match)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **17 / 500** | Distinct sampled entries with ≥1 defect (`5` overlap two categories) |
| **Sample defect rate** | **3.40%** (`3.4%`) | 95% Wilson CI: **[2.13%, 5.38%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **16 / 500** (`3.20%`) | Initialism/name hijacks, archaic/regional Malay senses, narrow/colloquial `S0`, `digunakan` voice inversion, `apakah` stub, `memberikan -> berikan` |
| 2. `wrong_pos` | **5 / 500** (`1.00%`) | Non-lexical `name` hijacks (`antara`, `si`, `api`), `[pron] be` (`apakah`), `[noun]` on interjection/adverb variant (`silahkan`) |
| 3. `broken_lemma_or_inflection_link` | **1 / 500** (`0.20%`) | `memberikan -> berikan` (`S0:[adj] have a fish`) instead of `beri` (`to give`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-section, placeholder-only, or garbage-IPA entries in sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, HTML/wiki markup, stray invisible chars, or non-NFC keys across all 4 tables in sample |
| **Top-500 raw coverage** | **98.4%** (`492 / 500`) | `492` exact hits in `R1..R500`, `0` inflection-only hits, `8` unresolved (`4` clitics, `1` hyphen-split, `3` missing words) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `yang` at `R1` through `#500` `panas` at `R509`) in `/tmp/lector-dict-audit/bundles/id-top500.txt`, drawn from `scripts/coverage-corpus-id.txt` (`4,902` plain-Latin tokens `[a-z-]+` from `wordfreq-id`). Skipping `8` unresolved tokens in `R1..R500` plus `R506` `maupun` leaves `500` `EXACT` entries (`0` `INFL`-only resolutions).
- **Direct SQLite verification:** Every sampled entry was reviewed line-by-line, and all multi-sense entries, `form-of` targets, `ipa` / `etymology` / `related_forms` fields, and outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were inspected read-only against `/tmp/lector-dict-audit/dbs/dictionary-id.db` and cross-checked against `ReaderApp/api/src/lib/lookup/entry.ts` and `ReaderApp/languages/id/manifest.ts`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`PROPER_NOUN_S0` (`6` flagged):** Four are genuine top-500 Indonesian proper nouns (`#058 indonesia`, `#164 jakarta`, `#168 inggris`, `#218 allah`; likewise unflagged `#320 islam`, `#344 jawa`, `#385 amerika`, `#433 jepang`, `#444 april`, `#451 bandung`, `#480 bumi` `[name] Earth`). Conversely, **`#201 antara`** (`Antara` news agency) and **`#252 si`** (`Sarekat Islam`) hijack core Indonesian function words and **are** flagged.
  - **`ABBREV_S0` (`7` flagged):** Four reflect genuine Indonesian abbreviations/initialisms matching their `wordfreq-id` tokens (`#159 yg` -> `yang`, `#328 al` -> `angkatan laut` alongside prefix `al-`, `#378 km` -> `kamu` in chat/subtitle text though `kilometer` is absent, `#419 dr` -> `dari` while punctuated `dr.` holds `dokter`, `#488 pt` -> `perseroan terbatas`). Conversely, **`#252 si`** (`Sarekat Islam`) and **`#416 api`** (`Akademi Penerbang Indonesia`) hijack core Indonesian words (`si` article, `api` `"fire"`) and **are** flagged.
  - **`LETTER_OR_CHAR_S0` (`4` flagged):** `#173 d`, `#260 i`, and `#426 b` reflect `wordfreq` punctuation/hyphen/Roman-numeral splits and are not standalone Indonesian words; `#371 rp` (`[symbol] rupiah`) is the official currency symbol (`0` defects).
  - **`AFFIX_LEMMA_INFL` (`1` flagged):** `#201 antara` carries an incoming `alternative` inflection row to prefix `antar-` (`[prefix] inter-`, `1` sense in `entries`), which is masked by `EXACT` match on `antara` (`8` senses). Counted under Category 1 & Category 2 for its `Antara` proper-noun hijack, not Category 3.
  - **Valid `form-of`, colon headers, & dual-POS polysemy excluded:** All `28` trailing-colon definitions (`#047 tahun`, `#050 hari`, `#074 salah`, `#101 rumah`, etc.) expand cleanly at `S1+`. Self-referential `#021 anda` includes its inline gloss `(“you, your”)`, which `ReaderApp` extracts cleanly (`S1` `"to be deliberately intercepted"` sits before `S2`). Valid `active`/`passive`/`alternative`/`nonstandard` glosses with existing substantive lemmas (`#030 tapi`, `#033 menjadi`, `#083 membuat`, `#118 mulai`, `#137 melihat`, `#182 terbaik`, `#184 mendapatkan`, `#219 dimana`, `#220 disini`, `#222 mencari`, `#240 mengatakan`, `#256 apapun`, `#259 dilakukan`, `#301 mu`, `#339 mengambil`, `#353 mendapat`, `#369 membawa`, `#380 menerima`, `#381 menuju`, `#399 mempunyai`, `#402 menunggu`, `#406 memberi`, `#459 tau`, `#465 dibuat`, `#466 gak`, `#494 iya`) and close dual-POS/polysemous entries (`#015 dalam`, `#036 jadi`, `#053 dapat`, `#059 saja`, `#104 benar`, `#141 sedang`, `#142 sekali`, `#144 hati`, `#152 suka`, `#169 selamat`, `#191 depan`, `#249 menurut`, `#286 pesawat`, `#295 perempuan`, `#297 anggota`, `#299 film`, `#327 utama`, `#329 alasan`, `#368 mampu`, `#413 surat`, `#467 jasa`, `#482 informasi`) were not penalized.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 16 / 500)

Zero entries have missing senses or empty glosses, and all `28` colon-header senses expand cleanly at `S1+`. However, **16 entries** fail at `sort_order = 0` because `sensesRanked = false` preserves Wiktionary alphabetical POS/etymology ordering and case-folded initialisms, alongside one voice-inverted `active of` gloss (`digunakan`), one broken two-letter gloss (`apakah`), and one homograph-hijacked lemma target (`memberikan -> berikan`):

| #Index | Corpus Rank | Word | Actual (`S0`) | Expected (`S0`) |
| --- | ---: | --- | --- | --- |
| `#004` | 4 | `ini` | `[adv] only, just` (`S1–S4 [det] this`, `S5 [pron] this`) | `[det]` / `[pron] this` |
| `#009` | 9 | `bisa` | `[noun] venom: a poison carried by an animal...` (`S1` `bad`; `S2 [verb] can, be able`) | `[verb] can, be able` |
| `#081` | 81 | `sampai` | `[intj] bye` (`S1 [prep] to`, `S2 [prep] until`, `S3 [verb] to arrive`) | `[prep] until; to` / `[verb] to arrive` |
| `#093` | 93 | `atas` | `[adv] upstairs` (`S1 [prep] on, upon, on top of`, `S2 [prep] upper, above`) | `[prep] on, upon, on top of; above` |
| `#127` | 127 | `kan` | `[noun] apheretic form of langkan` (`balustrade`; `S1` `bukan`, `S2` `akan`) | `[adv] apheretic form of bukan` / `akan` |
| `#145` | 145 | `hingga` | `[noun] limit, boundary; end` (`S1 [conj] until`) | `[conj] until` |
| `#177` | 178 | `tanggal` | `[verb] to fall out` (`S1 [noun] date (day and month)`) | `[noun] date (day and month)` |
| `#201` | 202 | `antara` | `[name] the Indonesian national news agency...` (`S3 [prep] between`, `S4 [prep] among`) | `[prep] between, among` |
| `#210` | 211 | `apakah` | `[pron] be` (`S1 [conj] whether`; omits interrogative `what?` / question marker) | `[particle]/[pron] what?` / `[conj] whether` |
| `#243` | 244 | `digunakan` | `[verb] active of gunakan` (factually inverted: `di-` is passive) | `[verb] passive of gunakan` (`to be used`) |
| `#248` | 249 | `memberikan` | `[verb] active of berikan` (no inline gloss; `berikan` `S0` is `[adj] have a fish`) | `[verb] to give` / `active of beri` |
| `#252` | 253 | `si` | `[name] initialism of Sarekat Islam` (`S1–S4` initialisms; `S5–S8 [article]`) | `[article]` personal definite article (`si`) |
| `#401` | 406 | `mengenai` | `[verb] active of kenai` (`to hit`; dominant `S1 [prep] of; about; on; regarding`) | `[prep] regarding, about, concerning` |
| `#416` | 421 | `api` | `[name] initialism of Akademi Penerbang Indonesia` (`S1–S4` initialisms; `S5 [noun] fire`) | `[noun] fire` |
| `#445` | 453 | `bahan` | `[noun] chip, flake: a small piece broken from...` (`S1 [noun] material:`) | `[noun] material, matter, ingredient` |
| `#499` | 508 | `nyaman` | `[adj] fresh, invigorating` (`S1` `healthy`, `S2` `delicious, tasty`; `S3` `pleasant, comfortable`) | `[adj] comfortable, pleasant` |

*(Downstream impact: Because `#252 si` and `#416 api` lead with uppercase initialisms, they also surface initialism pronunciations `/ˈɛs.i/` and `/a.ˈpe.i/` instead of `/si/` and `/ˈapi/`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 5 / 500)

Five sampled entries violate the strict POS rubric (`0` NULL/empty/invalid POS rows DB-wide):
- **Case-folded `name` hijacks (`3`):** `#201 antara`, `#252 si`, and `#416 api` carry `S0.pos = name` ahead of top-500 prepositions, articles, and everyday nouns (`between`, personal article `si`, `fire`).
- **Direct POS/gloss contradictions (`2`):** `#210 apakah` tags the bare English verb gloss `"be"` as `pron`, and `#439 silahkan` tags `"nonstandard form of silakan"` as `noun` even though `silakan` is `[intj]`/`[adv]` (`"please"`), never a noun.

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#201` | 202 | `antara` | `[name]` (`the Indonesian national news agency organized as a statutory corporation`) | `prep` (`between, among`) |
| `#210` | 211 | `apakah` | `[pron]` (`be`) | `particle` / `pron` (`what?`) or `conj` (`whether`) |
| `#252` | 253 | `si` | `[name]` (`initialism of Sarekat Islam`) | `article` / `particle` |
| `#416` | 421 | `api` | `[name]` (`initialism of Akademi Penerbang Indonesia`) | `noun` (`fire`) |
| `#439` | 447 | `silahkan` | `[noun]` (`nonstandard form of silakan`) | `intj` / `adv` (`please`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 1 / 500)

There are `0` orphaned `inflections` rows, `0` `inflections` targeting zero-sense entries, and `0` self-loop `inflections` DB-wide. Across the 500 sampled entries, **1 surface form** resolves via its sole `inflections` link to a homograph-hijacked lemma:

| #Index | Corpus Rank | Word | Actual Winning `inflections` Row (`rowid 1`) | Expected Winning Lemma |
| --- | ---: | --- | --- | --- |
| `#248` | 249 | `memberikan` | `berikan (active)` (`rowid=22428` -> `[adj] have a fish`, `ber- + ikan`, ahead of `S3` `synonym of beri`) | `beri` (`[verb] to give`) or `berikan` (`to give`) |

*(Noisy `inflections` rows masked by `EXACT` headword lookup: Base lemmas with substantive `S0` senses also carry spurious incoming `inflections` rows that are masked at runtime by `EXACT` matching—most visibly `#001 yang -> sayang`, `#011 ada / #148 pun -> adapun`, `#058 indonesia -> baja`, `#059 saja -> saya`, `#100 para -> parasut`, `#154 jalan -> berjalan`, `#172 agar -> agar-agar`, `#192 ku -> kalimantan utara`, `#201 antara -> antar-`, `#252 si -> seksi`, `#288 kelas -> mengelas`, `#320 islam -> selam`, `#387 kaki -> khaki`, `#388 kapan -> kafan`, `#403 raja -> raya`, `#446 data -> datum [S0: synonym of tanggal]`, `#450 sana -> angsana`, `#452 besok <-> esok`, `#455 perang -> pirang`, `#477 tugas -> tukas`, and `#485 mengalami -> alami [S0: natural]`. Additionally, secondary `form-of` pointers in `#100 para S2` `para-para` and `#133 masalah S1` `masyaallah` lack target entries in `entries`, though both retain inline English glosses.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token is a valid Indonesian headword, variant, proper name, abbreviation, or corpus-split letter with valid English definitions and clean IPA where present (`469 / 500` have IPA; `31 / 500` lack IPA). *(Note as non-blocking sub-sense noise: `#027 apa` leaks an unparsed example sentence `"Apa dia ngerti?\nDoes he understand?"` across `S3–S5`, and `#017 kita` / `#045 kami` carry table-footnote strings and `"-"` in `related_forms`.)*

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. Direct SQLite and codepoint inspection confirms zero `U+FFFD`, zero mojibake, zero HTML/wiki markup, zero stray control/bidi/invisible characters, zero PUA/IDC codepoints, and 100% NFC ASCII/Latin keys across all `entries`, `senses`, `inflections`, and `related_forms` rows for the 500 sampled entries.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-id.txt` (`4,902` lowercase plain-Latin tokens `[a-z-]+` from `wordfreq-id`).
- **Raw top-500 coverage:** **`98.4%`** (`492 / 500` exact hits across `R1..R500`; `0` inflection-only hits; cutoff rank `R509` for `500` distinct resolved entries after additionally skipping `R506` `maupun`).
- **Unresolved tokens in `R1..R500` (`8`):**
  - **Clitic / suffixed forms (`4`):** `R376 satunya` (`satu` + `-nya`), `R437 dirinya` (`diri` + `-nya`), `R444 namanya` (`nama` + `-nya`), and unhyphenated clitic `R148 nya` (stored in `entries` under `-nya`). `ReaderApp`'s `languages/id/manifest.ts` peels `-nya`, `-ku`, `-mu`, `-lah`, `-kah`, `-pun` at runtime, recovering `satunya`, `dirinya`, and `namanya`.
  - **Corpus hyphen-split (`1`):** `R324 masing` (`wordfreq-id` splits `masing-masing`, which exists in `entries` as `[adj] respective`).
  - **Genuine missing headwords (`3`):** `R258 berbagai` (`"various, diverse"`, though `ReaderApp` runtime `ber-` peeling reaches `bagai` `[noun] kind, type, variety`), `R311 yah` (colloquial variant of `ya`), and `R430 sang` (honorific definite article `"the"`, completely absent from `entries`) — plus `R506 maupun` (`"or / as well as"`, just past `R500`).
- **Estimates:** `raw_unresolved = 8`, `genuine_missing_estimate = 3`, `agglutinative_or_clitic_estimate = 4`.
- **Sample IPA sparsity:** `31 / 500` (`6.20%`) sampled entries lack `ipa` (primarily abbreviations/variants/prefixed verbs like `yg`, `dr`, `rp`, `silahkan`, `sebuah`, `melakukan`, `mendapat`, `memberi`, `menurut`, `terdapat`, `berusaha`, `muncul`, `kadang`, `iya`, `berasal`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking flags:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `34,999` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty gloss senses, `0` `NULL`/empty POS senses, `0` orphaned `inflections` rows, `0` `inflections` targeting zero-sense entries, `0` self-loop `inflections`, and `0` `table-tags`/`inflection-template` rows.
- **Inflection & sense extraction anomalies:**
  - `914` `error-unrecognized-form` `inflections` rows (`236` bare, `194` with `passive`, `121` with `active`, etc.) and `5,880` `canonical` rows (`29,637` total `inflections`).
  - `10` `di-` passive verbs (`digunakan`, `dikejar-kejar`, `dikompas`, `diiring`, `digigit`, `disudahkan`, `dirayakan`, `dimanfaatkan`, `dipasifkan`, `direbahkan`) carry inverted `active of <lemma>` glosses in `senses`.
  - `1` sense DB-wide contains embedded newlines (`#027 apa S3`: `"do (question marker)\nApa dia ngerti?\nDoes he understand?"`, spilling into `S4–S5`).
- **DB-wide IPA sparsity:** `9,519 / 34,999` (`27.20%`) entries lack `ipa`.
- **Full-DB encoding scan:**
  - `entries.etymology:control_or_invisible`: `23` rows in `id-stats.json` (`25` entries total when counting `U+034F`: `60` × `U+2060` WORD JOINER around `/⁠...⁠/`, `3` × `U+034F` COMBINING GRAPHEME JOINER, and `1` × `U+202C` POP DIRECTIONAL FORMATTING — none in the top 500).
  - `0` `U+FFFD`, `0` mojibake, `0` HTML/wiki markup, and `0` non-NFC keys DB-wide.
- **Full-DB junk scan:**
  - `entries.non_target_script` (`230` rows): mostly period-terminated abbreviations (`ph.d.`, `u.s.`, `dr.`, `ed.`, `no.`, `jl.`), leetspeak/alphanumeric slang (`4l`, `3m`, `3s`, `7an`, `3ntot`, `70l0l`), Latin/biblical multi-word phrases (`a contrario`, `1 tawarikh`).
  - `entries.punct_or_digit_only` (`2` rows: `-2`, `8390`).
  - `senses.boilerplate` (`5` rows: `non`, `cetera`, `parang`, `greha` cross-refs + `sampai jumpa: see you later` false hit); `senses.stub_lt2` (`1` row: valid `#077 sebuah: "a"`).
  - `related_forms` placeholders: `5` `"-"` rows (`kita`, `kami`, `beliau`, `-ku`, `-mu`), plus pronoun-table footnote strings attached to `kita` / `kami`.

---

## Actionable Recommendations

1. **Populate `entries.rank` from `scripts/coverage-corpus-id.txt` and rank `senses` (resolves 13 Category 1 and 3 Category 2 defects):**
   - Demote case-folded uppercase initialisms/proper names (`antara`, `si`, `api`), archaic/regional Malay senses (`ini`, `bisa`, `kan`, `hingga`, `tanggal`, `bahan`, `nyaman`), and narrow/colloquial glosses (`sampai`, `atas`, `mengenai`) below core modern Indonesian senses, and also re-rank `berikan` (`S3: synonym of beri` -> `S0`, above `ber- + ikan` `"have a fish"`) so `memberikan` resolves cleanly to `"to give"`.
2. **Fix Wiktionary voice/POS extraction bugs and add missing high-frequency Indonesian words (resolves `#210 apakah`, `#243 digunakan`, `#248 memberikan`, `#439 silahkan`, and top-500 gaps):**
   - Correct the `di-` passive template extraction emitting `"active of <lemma>"` (`10` rows including `#243 digunakan`), fix `apakah` (`S0:[pron] be`) and `silahkan` (`pos=noun` -> `intj`/`adv`), strip embedded example-sentence lines from `#027 apa` (`S3–S5`), and filter `"-"` / table-footnote artifacts from `related_forms`.
   - Add missing top-500 headwords/aliases (`berbagai`, `sang`, `yah`, `maupun`, standalone `nya -> -nya`, `km -> kilometer`, `dr -> dokter`), and strip `\p{Cf}` / `U+034F` invisible characters from `entries.etymology` (`25` rows DB-wide).
