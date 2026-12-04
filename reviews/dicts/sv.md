# Swedish (`sv`) Dictionary Quality Audit

- **Language:** Swedish (`sv`)
- **Release Tag:** `dict-sv-2026-11-13`
- **SHA-256:** `62623c3447211f0231d51b115fcfab1cfaba869bb7e89ead6515ca11ab238002`
- **File Size:** `75.82 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Swedish.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database Scale:** `303,289` entries · `360,140` senses · `309,319` inflections · `43,224` related forms · `0` ranked entries
- **Sample Evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-sv.txt` (`R1` `är` through `R501` `ingenting`; `100%` exact headword hits in `entries`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **59 / 500** | Distinct sampled entries with >=1 defect |
| **Defect rate** | **11.80%** (`11.8%`) | 95% Wilson CI: **[9.26%, 14.92%]** |
| `wrong_or_missing_first_sense` | **37 / 500** (`7.40%`) | `i` missing `in` (`i/languages m to z` split), homograph/POS hijacks, participle-before-verb ordering |
| `wrong_pos` | **1 / 500** (`0.20%`) | `character` (`i`) overriding core preposition `in` |
| `broken_lemma_or_inflection_link` | **23 / 500** (`4.60%`) | 17 inflected pronouns hijacked by `{{sv-pronouns}}` (`de` first) + 6 unranked `rowid` tie-break losses |
| `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-leak, boilerplate-only, or garbage-IPA entries in sample |
| `encoding_problem` | **0 / 500** (`0.00%`) | Zero `U+FFFD`, mojibake, raw markup, HTML entities, or stray control chars in sample |
| **Top-500 raw coverage** | **99.8%** (`499 / 500`) | `499` exact hits, `0` inflection hits, `1` unresolved English corpus leak (`of` at `R411`) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all 500 lines (`#001` `är` through `#500` `ingenting`) of `sv-top500.txt`, drawn sequentially from `scripts/coverage-corpus-sv.txt` (`4,968` tokens from `wordfreq-sv`, Swedish alphabet + hyphen). Skipping the sole unresolved English leak `of` at `R411` yields 500 unique resolved dictionary entries by cutoff rank `R501`, all via `EXACT` match in `entries`.
- **Direct DB inspection:** Every line `#001`–`#500` was read directly, and all multi-POS entries, `form-of` targets, outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid`, `etymology`, `ipa`, and `related_forms` were inspected via read-only `bun:sqlite` / `sqlite3 -readonly` queries on `/tmp/lector-dict-audit/dbs/dictionary-sv.db`.
- **Automated flag calibration (`FLAGS` used strictly as leads):**
  - **`DANGLING_COLON` (`16` flagged):** All `16` entries use valid multi-row Wiktionary headers (`"inflection of <lemma>:"` + `S1`/`S2` sub-tags) and were **not** flagged for punctuation. Twelve (`#059 gör`, `#097 hela`, `#133 kom`, `#145 nya`, `#187 olika`, `#237 stora`, `#296 vissa`, `#345 gamla`, `#418 lär`, `#423 egna`, `#425 hör`, `#434 snälla`) are completely valid, while four (`#034 bara`, `#366 visa`, `#367 använda`, `#368 började`) are flagged under Category 1 because a minor adjective inflection block (`bar`, `vis`, `använd`, `börjad`) buries the dominant adverb or verb meaning.
  - **`LETTER_OR_CHAR_S0` (`8` flagged):** Seven single-letter corpus tokens (`#179 e`, `#193 a`, `#231 s`, `#311 o`, `#448 c`, `#477 p`, `#496 t`) arise from period-stripped Swedish abbreviations (`bl.a.`, `t.ex.`, `o.s.v.`, `p.g.a.`, `s.k.`), hyphenated compounds (`e-post`, `T-bana`), or nonstandard eye-dialect (`e` = *är*) rather than standard standalone Swedish words and were **not** flagged. By contrast, **`#005 i`** is the #5 word in Swedish (`in, into, at`) and was flagged under both `wrong_or_missing_first_sense` and `wrong_pos`.
  - **`PROPER_NOUN_S0` (`2` flagged) & `ABBREV_S0` (`4` flagged):** Proper names (`#091 sverige`, `#209 stockholm`, `#314 sveriges`, `#438 göteborg`, `#461 malmö`) and standard Swedish abbreviations/initialisms (`#325 usa`, `#374 sd`, `#488 ca`, `#322 m`) are valid; only **`#216 va`** (`initialism of vatten och avlopp` burying spoken `va` = `what?` / `var` / `vara`) was flagged. Similarly, `#238 the` enters the sample via English corpus noise but accurately records the valid traditional Swedish spelling `alternative spelling of te (tea)` and was not penalized.
  - **Unflagged POS-order polysemy (not counted as defects):** Seventeen entries open with a genuine, common modern Swedish meaning in an earlier alphabetical Wiktionary POS before an even higher-frequency function/verb sense: `#011 för` (`too` before `for`), `#012 med` (`also/along` before `with`), `#026 var` (`where` before `was/were`), `#060 få` (`few` before `get/may`), `#063 än` (`still/yet` before `than`), `#081 andra` (`second` before `other`), `#089 vid` (`wide` before `at/by`), `#109 mitt` (`in the middle` before `my`), `#153 gång` (`walking` before `time/occasion`), `#257 såg` (`a saw` before `saw [past of se]`), `#289 händer` (`hands` before `happens`), `#319 kör` (`choir` before `drives`), `#364 tro` (`belief` before `believe`), `#400 tur` (`tour` before `turn`/`luck`), `#431 vilja` (`will` before `want`), `#454 åker` (`field` before `goes/rides`), and `#479 delar` (`parts` before `shares`). These are excluded per the polysemy rubric and addressed in recommendations.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 37 / 500)

Thirty-seven sampled entries fail at `sort_order = 0`. One critical entry (`#005 i`) completely lacks its core preposition senses because `wiktextract` emitted them under the subpage key `i/languages m to z`. The remaining 36 reflect `ranked_entries = 0` (`sensesRanked = false`), allowing rare/archaic homographs, loanwords, abbreviations, slang/colloquial senses, chemical elements, stripped-reflexive glosses (`sätta`), and participial adjective inflections (`gjort`, `gjorde`, `fortfarande`, `använda`, `började`, `tänkte`, `hört`) to outrank core Swedish meanings.

| #Index | Rank | Word | Actual (`S0`) | Expected Primary Sense |
| --- | --- | --- | --- | --- |
| `#005` | `R5` | `i` | `[character] The ninth letter of the Swedish alphabet...` (`S1` `ye`; preposition omitted) | `[prep] in, into, at` (stranded on `i/languages m to z`) |
| `#008` | `R8` | `en` | `[pron] object form of the indefinite pronoun man ("one," "you")` | `[article] a, an` (`S3`; `[num] one` at `S2`) |
| `#010` | `R10` | `som` | `[adv] at its/his/hers` (`S1` `the`, superlative-phrase fragments) | `[pron] who, which, that` (`S5`) / `[conj] as, like` (`S2`) |
| `#027` | `R27` | `ska` | `[noun] ska; a style of dance music` | `[verb] will, shall, be going to` (`S1`–`S6`) |
| `#034` | `R34` | `bara` | `[adj] inflection of bar:` (`bare`) | `[adv] just, only` (`S3`) |
| `#041` | `R41` | `vill` | `[adj] lost (not knowing place or directions)` | `[verb] present indicative of vilja` (`wants`, `S1`) |
| `#045` | `R45` | `får` | `[noun] sheep (animal)` (`S0`–`S3` sheep/mutton senses) | `[verb] present indicative of få` (`gets, may`, `S4`) |
| `#049` | `R49` | `skulle` | `[noun] an attic, a loft, a hayloft...` (`S1` church balcony) | `[verb] past indicative of ska / skola` (`would, should`, `S2`–`S4`) |
| `#051` | `R51` | `min` | `[noun] min; minute` (`S1` `minimum`) | `[pron] my, mine` (`S2`–`S3`) |
| `#065` | `R65` | `efter` | `[adj] slow (from notion of behind others)` | `[prep]`/`[adv] after` (`S1`–`S6`) |
| `#066` | `R66` | `göra` | `[noun] work, task` | `[verb] to do, to make` (`S1`–`S5`) |
| `#086` | `R86` | `mot` | `[noun] A point where two or more objects meet (e.g. the joint of two bones).` (`S0`–`S3`) | `[prep] to, toward(s); against` (`S4`–`S6`) |
| `#099` | `R99` | `sin` | `[noun] Dryness, the state of having run dry.` | `[pron] his/her/its/their (own)` (`S1`) |
| `#171` | `R171` | `gjort` | `[adj] indefinite neuter singular of gjord` | `[verb] supine of göra` (`done, made`, `S1`) |
| `#186` | `R186` | `gjorde` | `[adj] definite natural masculine singular of gjord` | `[verb] past indicative of göra` (`did, made`, `S1`) |
| `#200` | `R200` | `fortfarande` | `[verb] present participle of fortfara` (`S1` `continuing`) | `[adv] still; up to a time` (`S2`) |
| `#216` | `R216` | `va` | `[noun] initialism of vatten och avlopp (“water and sewer”)` (`S0`–`S2`) | `[intj] huh? what?` / `[verb] vara, var` / `[pron] vad` (`S3`–`S6`) |
| `#286` | `R286` | `ännu` | `[adj] another, else` | `[adv] still, yet, even` (`S1`–`S4`) |
| `#316` | `R316` | `egen` | `[adj] peculiar, eccentric, odd, unique, personal, individualistic` | `[pron]`/`[adj] own, of one's own` (`S1`) |
| `#331` | `R331` | `skall` | `[noun] a loud or shrill and widely audible sound...` (`S1` `a bark`) | `[verb] present indicative of skola, shall` (`S2`) |
| `#359` | `R359` | `visar` | `[noun] indefinite plural of vise` (`queen bees`) | `[verb] present indicative of visa` (`shows`, `S1`) |
| `#366` | `R366` | `visa` | `[adj] inflection of vis:` (`wise`; `S3` song, `S4` plural of `visum`) | `[verb] to show, to display` (`S5`–`S7`) |
| `#367` | `R367` | `använda` | `[adj] inflection of använd:` (`used`) | `[verb] to use (employ, apply)` (`S3`) |
| `#368` | `R368` | `började` | `[adj] inflection of börjad:` | `[verb] past indicative of börja` (`began`, `S3`) |
| `#371` | `R371` | `gången` | `[verb] past participle of gå` (`gone`, archaic; `S1` `past`) | `[noun] definite singular of gång` (`the time`, `S2`) |
| `#387` | `R387` | `tänkte` | `[adj] definite natural masculine singular of tänkt` | `[verb] past indicative of tänka` (`thought`, `S1`) |
| `#395` | `R395` | `bakom` | `[adj] slow (from notion of behind others)` | `[prep]`/`[adv] behind` (`S1`–`S2`) |
| `#402` | `R402` | `bor` | `[noun] boron (chemical element)` (`S1` plural of `bo`) | `[verb] present indicative of bo` (`lives, resides`, `S2`) |
| `#409` | `R409` | `hittar` | `[noun] indefinite plural of hit` (`hit songs`) | `[verb] present indicative of hitta` (`finds`, `S1`) |
| `#419` | `R420` | `nåt` | `[noun] a groove, a fold` (`S1` seam/joint) | `[pron] syncopic form of något` (`something, anything`, `S2`–`S4`) |
| `#433` | `R434` | `grund` | `[adj] shallow` | `[noun] ground, foundation, basis, reason` (`S1`–`S4`) |
| `#443` | `R444` | `lära` | `[noun] teachings` (`S0`–`S3` theory/doctrine/apprenticeship) | `[verb] to teach, instruct; to learn, study` (`S4`–`S8`) |
| `#446` | `R447` | `sätta` | `[verb] to sit; to move oneself into a sitting position` (stripped reflexive tag) | `[verb] to put or place; to set` (`S2`–`S3`, with `sätta sig` tagged reflexive) |
| `#486` | `R487` | `mål` | `[noun] language; dialect` (`S1` juridical case) | `[noun] target, goal, destination` (`S2`–`S4`) / `meal` (`S5`) |
| `#489` | `R490` | `fint` | `[noun] a feint (movement made to confuse an opponent...)` | `[adj] indefinite neuter singular of fin` (`nice, fine`, `S1`) |
| `#490` | `R491` | `hört` | `[adj] indefinite neuter singular of hörd` | `[verb] supine of höra` (`heard`, `S1`) |
| `#495` | `R496` | `skrev` | `[noun] a crotch` (`S1` obsolete wine measure) | `[verb] past indicative of skriva` (`wrote`, `S2`) |

*(Downstream impact: `S0` hijacks on `göra`, `visa`, `använda`, `lära`, `egen`, `få`, `vilja`, `ska`, and `skall` also degrade `INFL` lemma previews for `#059 gör`, `#045 får`, `#104 fick`, `#185 fått`, `#041 vill`, `#359 visar`, `#414 använder`, `#418 lär`, and `#423 egna`, while `#049 skulle` `/²skɵˌlːə/`, `#051 min` `/miːn/`, and `#099 sin` `/siːn/` carry the IPA of the hijacking homograph.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 1 / 500)

One top-500 entry has a non-lexical `S0.pos` (`character`) replacing a core Swedish preposition (`prep`). Zero entries have `NULL`, empty, or invalid POS tags, and zero entries have a POS tag directly contradicting `S0.gloss`.

| #Index | Rank | Word | Actual (`S0.pos` & Gloss) | Expected (`S0.pos`) |
| --- | --- | --- | --- | --- |
| `#005` | `R5` | `i` | `character` (`The ninth letter of the Swedish alphabet, written in the Latin script.`) | `prep` (`in, into, at`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 23 / 500)

While there are **0** orphaned inflections, **0** links to zero-sense lemmas, and **0** missing `form-of` targets across the 500 entries, **23 inflected surface forms** resolve to a wrong or unrelated winning lemma in `inflections` (`ORDER BY (e.rank IS NULL), e.rank, i.rowid LIMIT 1`):

- **17 inflected/oblique/possessive pronouns hijacked by Wiktionary's `{{sv-pronouns}}` navbox:** Because `wiktextract` expands Swedish Wiktionary's 47-pronoun comparison table into `personal,pronoun` `inflections` rows on every pronoun starting with **`de` ("they", `rowid` first)**, all 17 inflected pronoun forms below resolve to `de` instead of their true base pronoun:
  - `#033` `R33` `mig` -> `de` (`rowid=334`) ahead of `jag` (`rowid=343`)
  - `#052` `R52` `dig` -> `de` (`rowid=617`) ahead of `du` (`rowid=623`)
  - `#105` `R105` `oss` -> `de` (`rowid=1851`) ahead of `vi` (`rowid=1853`)
  - `#140` `R140` `mina` -> `de` (`rowid=523`) ahead of `min` (`rowid=543`)
  - `#151` `R151` `hans` -> `de` (`rowid=996`) ahead of `han` (`rowid=1004`)
  - `#161` `R161` `ens` -> `de` (`rowid=1567`) ahead of `en` (`rowid=1568`)
  - `#162` `R162` `er` -> `de` (`rowid=2180`) ahead of `era` (`rowid=2185`) and `ni` (`rowid=2189`)
  - `#166` `R166` `sina` -> `de` (`rowid=1757`) ahead of `sin` (`rowid=1762`)
  - `#168` `R168` `sitt` -> `de` (`rowid=1708`) ahead of `sin` (`rowid=1713`)
  - `#184` `R184` `ditt` -> `de` (`rowid=759`) ahead of `din` (`rowid=774`)
  - `#189` `R189` `honom` -> `de` (`rowid=901`) ahead of `han` (`rowid=909`)
  - `#217` `R217` `våra` -> `de` (`rowid=2086`; lacks non-navbox `vår` row, only navbox `vår` at `rowid=2114` and colloquial `våran` at `rowid=2131`)
  - `#234` `R234` `dina` -> `de` (`rowid=806`) ahead of `din` (`rowid=821`)
  - `#284` `R284` `henne` -> `de` (`rowid=1091`) ahead of `hon` (`rowid=1117`)
  - `#327` `R327` `hennes` -> `de` (`rowid=1187`) ahead of `henne` (`rowid=1221`) and navbox `hon` (`rowid=1213`)
  - `#344` `R344` `vårt` -> `de` (`rowid=1992`; lacks non-navbox `vår` row, only navbox `vår` at `rowid=2020`)
  - `#408` `R408` `dess` -> `de` (`rowid=1425`) ahead of `den` (`rowid=1438`) and `det` (`rowid=1441`)
- **6 non-pronoun inflected forms losing unranked `rowid` tie-breaks to wrong homographs:**

| #Index | Rank | Word | Actual Winning `INFL` Row (`rowid 1`) | Expected Winning Lemma |
| --- | --- | --- | --- | --- |
| `#098` | `R98` | `sen` | `rowid=6789 -> se (active,archaic,imperative,plural)` (`to see`) | `sedan` (`rowid=6790`, `then, afterwards`) |
| `#142` | `R142` | `borde` | `rowid=32585 -> borda (active,dated,present,subjunctive)` (`to board a ship`) | `böra` (`rowid=32586`, `should, ought to`) |
| `#148` | `R148` | `annat` | `rowid=15884 -> andra (indefinite,neuter)` (`[adj] second`) | `annan` (`rowid=15885`, `other, else`) |
| `#264` | `R264` | `nån` | `rowid=24003 -> nå (active,archaic,imperative,plural)` (`to reach, attain`) | `någon` (`rowid=24004`, `someone, some`) |
| `#315` | `R315` | `ville` | `rowid=15614 -> villa (active,dated,present,subjunctive)` (`a villa / lead astray`) | `vilja` (`rowid=15615`, `to want`) |
| `#409` | `R409` | `hittar` | `rowid=4600 -> hit (indefinite,nominative,plural)` (`[adv] to here / hit songs`) | `hitta` (`rowid=4601`, `to find`) |

*(Note: Fifteen base/nominative pronoun lemmas—`det`, `jag`, `en`, `du`, `den`, `de`, `vi`, `man`, `han`, `min`, `ni`, `hon`, `din`, `sin`, `vår`—plus `dom`, `sig`, `dem`, and `deras` also carry the 46–47 `personal,pronoun` navbox rows, while non-inflected base headwords carry noisy incoming `alternative`/`archaic`/`reverse` rows such as `#484 lag -> lagstifta`, `#453 vecka -> veckosjö`, `#405 person -> persson`, `#090 ingen -> inge`, `#343 tv -> du`, `#012 med -> mede`, `#070 ta -> tag`, `#366 visa -> visum (singular)`, `#420 varandra -> varannan`, `#079 någon -> något`, and `#219 annan -> andra`. Because those headwords match via `EXACT` lookup rather than inflecting from another lemma, they are noted here rather than counted as broken surface links.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled key represents a genuine Swedish word, valid Swedish abbreviation/name (`usa`, `sd`, `ca`, `m`, `tv`, `ok`), traditional spelling (`the`), or `wordfreq` letter token (`e`, `a`, `s`, `o`, `c`, `p`, `t`).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled entries are clean NFC UTF-8 across `entries.word`, `entries.ipa`, `entries.etymology`, `senses.pos`, `senses.gloss`, `inflections`, and `related_forms`.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-sv.txt` (`4,968` tokens from `wordfreq-sv`).
- **Raw top-500 coverage:** **99.8%** (`499 / 500` resolved via `EXACT` lookup, `0` `INFL`-only hits, `0` fallback hits).
- **Unresolved tokens (`1`):**
  - `R411`: `of` — English preposition leaking into `wordfreq-sv` web/subtitle counts (`0` entries or inflections match `of`).
- **Estimates:** `raw_unresolved = 1`, `genuine_missing_estimate = 0`, `agglutinative_or_clitic_estimate = 0`.
- **IPA coverage in sample:** `325 / 500` (`65.0%`) entries carry IPA; `175 / 500` (`35.0%`, predominantly inflected forms) have `NULL` IPA.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking (`303,289` entries, `360,140` senses, `309,319` inflections, `43,224` related forms):**
  - `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `303,289` entries).
  - **Referential integrity:** `0` zero-sense entries, `0` empty gloss senses, `0` NULL/empty POS senses, `0` orphaned inflections, `0` inflections pointing to zero-sense entries, and `0` self-loop inflections.
- **Inflection tag & navbox artifacts:**
  - `0` `table-tags` / `inflection-template` rows; `0` bare `form` rows; `0` `multiword-construction` rows.
  - `2,571` `personal,pronoun` cross-linked rows generated from Wiktionary's `{{sv-pronouns}}` navbox.
  - `394` `error-unrecognized-form` rows (valid lemmas, e.g., `#177 bästa`, `#313 största`, `#401 vidare`, `#459 lilla`), `18` `canonical` rows (`#094 många -> mången`, `#206 flera -> fler`), and `3,219` `alternative` rows (producing noise such as `lag -> lagstifta`, `vecka -> veckosjö`, `person -> persson`).
- **Full-DB encoding scan (none in top-500 sample):**
  - `entries.etymology:control_or_invisible` (`10` entries): `8` with `U+2060` (WORD JOINER) in `gull`, `armenien`, `dotter`, `guld`, `sevilla`, `niding`, `spahandelin`, `sandelin`; `2` with `U+00AD` (SOFT HYPHEN) in `prenumerera`, `grosshandlare`.
  - `entries.etymology:wiki_markup` (`3` entries): unclosed `]]` in `hbt`, `hbtq`, `hbtqi`.
  - `related_forms`: `1` footnote-digit artifact (`1 -> mog1`).
- **Full-DB junk / extraction anomalies (none in top-500 sample):**
  - `entries.non_target_script` (`874` entries): mostly period-terminated abbreviations (`st.`, `p.o.`, `amer.`, `etc.`, `adj.`, `dr.`), hyphenated compounds with digits (`50-öring`), and Wiktionary subpage artifact **`i/languages m to z`** (which captured all `7` Swedish preposition/adverb senses of `i`, leaving `#005 i` broken with `"See the etymology at ."`!).
  - `entries.punct_or_digit_only` (`19` entries): standalone digits/punctuation (`1`, `&`, `@`, `-`, `=`, `§`, `·`, `112`, `180`, `”`).
  - `senses.stub_lt2` (`2` senses): `jag: "I"` and `i/languages m to z: "I"`.
  - `senses.boilerplate` (`35` senses): cross-reference stubs (`bana: See bana väg.`, `larva sig: See larva`, `makare: See -makare.`, etc., alongside 3 valid `"see ..."` glosses such as `vi ses: see you`, `vi syns: see you`, `genomskåda: see through...`).
- **Full-DB IPA sparsity:** `297,709 / 303,289` (`98.16%`) entries lack `ipa`, and homographs in the top 500 (`skulle`, `min`, `sin`) sometimes expose the minority homograph's IPA.

---

## Actionable Recommendations

1. **Recover Wiktionary subpage split `i/languages m to z` into `i` (`#005`):** Merge or redirect `i/languages m to z` (`7` senses including `[prep] in; located inside`) onto the base `i` entry (removing the `"See the etymology at ."` stub and the subpage artifact key).
2. **Strip `{{sv-pronouns}}` cross-pronoun navbox rows during Swedish `kaikki` ingestion:** Filter `inflections` rows carrying `personal` and `pronoun` (or emit only self-paradigm rows per pronoun lemma), eliminating all `17` top-500 pronoun inflection hijacks to `de` (`2,571` rows DB-wide) and restoring true lemmas for `mig`, `dig`, `oss`, `mina`, `hans`, `ens`, `er`, `sina`, `sitt`, `ditt`, `honom`, `våra`, `dina`, `henne`, `hennes`, `vårt`, and `dess`.
3. **Populate `entries.rank` and rank `senses` by frequency & modern usage:**
   - Populating `entries.rank` from `scripts/coverage-corpus-sv.txt` immediately resolves the `6` non-pronoun `inflections` tie-break losses (`sen -> sedan`, `borde -> böra`, `annat -> annan`, `nån -> någon`, `ville -> vilja`, `hittar -> hitta`).
   - Reorder `senses.sort_order` so core closed-class POS (`prep`, `pron`, `det`, `article`, `conj`, `adv`), core verbs (`ska`, `vill`, `får`, `skulle`, `göra`, `skall`, `visar`, `visa`, `använda`, `började`, `tänkte`, `bor`, `hittar`, `lära`, `hört`, `skrev`, `gjort`, `gjorde`), and dominant modern meanings (`som`, `bara`, `efter`, `bakom`, `fortfarande`, `va`, `ännu`, `egen`, `gången`, `nåt`, `grund`, `sätta`, `mål`, `fint`, plus unflagged polysemes `få`, `vid`, `såg`, `kör`, `åker`, `gång`, `vilja`, `tro`) precede rare homographs, abbreviations, slang, chemical elements, and participial inflections. Also preserve `(reflexive)` qualifiers on `sätta` `S0` (`sätta sig`) and recompute entry-level IPA from the primary sense block (`skulle`, `min`, `sin`).
4. **Filter minor full-DB extraction artifacts:** Strip `U+2060` and `U+00AD` from the `10` affected `etymology` strings, clean the `3` unclosed `]]` markup strings (`hbt`, `hbtq`, `hbtqi`), drop noisy `alternative`/`archaic` reverse links (`lag -> lagstifta`, `vecka -> veckosjö`, `person -> persson`), fix `visum -> visa` singular tagging, and drop standalone digit/punctuation entries (`19` rows).
