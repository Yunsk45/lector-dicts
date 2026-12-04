# Mandarin Chinese (`zh`) Dictionary Quality Audit

- **Language:** Mandarin Chinese (`zh`)
- **Release tag:** `dict-zh-2026-11-13b`
- **SHA-256:** `7bead963cf4ae1e93e750fce32eb24cdaa79c93cbf6b9dc819fb57f292afb977`
- **File size:** `62.07 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Chinese.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `147,050` entries · `222,718` senses · `113,779` inflections · `703,701` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-zh.txt` (`500` `EXACT` hits; cutoff rank `R504`, skipping `4` unresolved tokens `R58 着`, `R159 这种`, `R273 两个`, `R282 这是`)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **55 / 500** | Distinct sampled entries with ≥1 defect |
| **Defect rate** | **11.00%** (`11.0%`) | 95% Wilson CI: **[8.55%, 14.05%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **55 / 500** (`11.00%`) | Polyphone mismatches (`14`), Classical/paleographic/surname S0 hijacks (`38`), truncated/boilerplate S0 stubs (`3`) |
| 2. `wrong_pos` | **0 / 500** (`0.00%`) | Zero null/empty/contradictory POS tags; all `10` `[name]` S0 entries are genuine countries/cities (`中国`, `美国`, etc.) |
| 3. `broken_lemma_or_inflection_link` | **0 / 500** (`0.00%`) | Zero orphans, zero zero-sense targets, zero self-loops; all `500` tokens resolve via `EXACT` match |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, Cantonese-only, boilerplate-only, or garbage-pinyin entries |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | Zero corruption (`#077 做` and `#137 爱` use intentional Unicode IDC glyph decomposition in `etymology`) |
| **Top-500 raw token coverage** | **99.2%** (`496 / 500`) | `496` exact hits, `0` inflection hits, `4` unresolved (`R58 着` genuine miss; `R159 这种`, `R273 两个`, `R282 这是` collocations) |

---

## Methodology & Sampling Notes

- **Sampling:** Inspected all `500` lines (`#001` `的` at `R1` through `#500` `具有` at `R504`) of `/tmp/lector-dict-audit/bundles/zh-top500.txt`, drawn from `scripts/coverage-corpus-zh.txt` (`4,896` Simplified Han tokens from `wordfreq`). All `500` sampled entries resolved via `EXACT` lookup in `entries`.
- **Direct SQLite & schema verification:** Audited `/tmp/lector-dict-audit/dbs/dictionary-zh.db` in read-only mode (`sqlite3 -readonly` / `bun:sqlite { readonly: true }`), inspecting `meta`, all `entries` (`word`, `ipa`, `etymology`), all `senses` (`sort_order`, `pos`, `gloss`) across all `202` single-character and `298` multi-character entries, and outgoing/incoming `inflections` rows.
- **Crucial release state (`zh_sense_ranked` absent in `dict-zh-2026-11-13b`):** Although `ReaderApp` `main` later added `zh_sense_ranked = 1` sense-ranking and `scripts/curated-entries/zh.json` (`着`, `想象`), the pinned `dict-zh-2026-11-13b` SQLite artifact has `sensesRanked = false` (no `zh_sense_ranked` key in `meta`, `0` ranked entries) and lacks `着` (`R58`). It DOES apply OpenCC Traditional-to-Simplified key folding (`zh-t2s-map.json`) and single-character dominant Mandarin pinyin (`zh-readings.json`), so `entries.ipa` is clean diacritic pinyin on all `500` entries — while `senses.sort_order = 0` still reflects raw Wiktionary/kaikki etymological or section order.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`PROPER_NOUN_S0` (`5` auto-flags ≤ R300; `0` defects):** `#030 中国`, `#067 美国`, `#110 日本`, `#156 香港`, `#185 北京` (plus `#298 台湾`, `#339 上海`, `#394 英国`, `#459 韩国`, `#471 法国` above `R300`) are genuine top-500 country and major city proper names (`[name]`) and are **not** flagged. Zero surname `[name]` hijacks appear in the top 500.
  - **`FORM_OF_MISSING_TARGET` (`1` auto-flag; false positive):** Fired on `#173 长` (`S0="long (of distance)"`) because `extract.ts`'s naive regex parsed `(of distance)` as a `form-of` target `distance)`. Inspected and confirmed not a missing `form-of` target; however, `#173 长` IS flagged under Category 1 because its `entries.ipa` holds **`zhǎng`** instead of dominant **`cháng`**, directly contradicting `S0` (`long (of distance)`).
- **`[character]` POS & living polysemy exclusions:**
  - All `202` single-character Han entries in the top 500 carry `pos = 'character'` uniformly on every sense (`S0..SN`, `48,850` single-Han senses DB-wide) because English Wiktionary files Chinese single-Han definitions under `===Han character===` rather than lexical POS headers (`ReaderApp` maps this at runtime via `inferZhCharacterPos` in `api/src/lib/lookup/lang/zh.ts`). In line with `extract.ts` (`lang !== 'zh'`) and the audit rubric, `[character]` is not double-counted as `wrong_pos`.
  - Entries whose `S0` is a genuine, high-frequency living modern Mandarin meaning alongside another common sense (`#003 在`, `#015 中`, `#031 月` *moon* before *month*, `#032 被` *bedding/quilt* before passive *by*, `#044 日` *Sun* before *day*, `#063 把` *to hold* before disposal marker, `#078 及` *to reach* before *and*, `#079 地` `dì` *earth* before `de`, `#088 得` `dé` *to get* before `de`/`děi`, `#089 所` *place*, `#134 才` *ability; talent* before *only*, `#142 第` *sequence; number*, `#168 跟` *heel* before *with*, `#190 则` *rule; law*, `#195 作为` *conduct; deeds* before *as*, `#210 像` *picture; image*, `#233 带` *belt; ribbon*, `#250 么` *topic/tact particle*, `#280 元` *first; initial*, `#345 发` *to shoot; launch*, `#349 本` *root; stem*, `#415 次` *order; sequence*, `#416 省` *to omit* before *province*, `#454 行` *to walk*, `#463 制` *to regulate*, `#488 占` `zhàn` *to occupy*) are excluded as valid living polysemy.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 55 / 500)

All `55` defects in the sample occur at `S0` (or `entries.ipa` vs `S0`) across three systemic Wiktionary/build-order patterns:

#### A. Polyphone & `entries.ipa`-vs-`S0` reading mismatches (`14` entries)

Because `zh-readings.json` updates `entries.ipa` to the dominant Mandarin pinyin without reordering `senses`, `13` polyphonic entries present senses from a secondary/archaic reading at `S0` ahead of the reading in `entries.ipa`, and `#173 长` carries the wrong dominant pinyin (`zhǎng` instead of `cháng`):

| #Index | Rank | Word | `ipa` | Actual DB `S0` (and buried target) | Expected Primary Sense / Reading |
| --- | ---: | --- | --- | --- | --- |
| `#001` | R1 | `的` | `de` | `[character] bright; clear; distinct` (`S0–S9` `dì`/`dí`, incl. `S3` archery target; `de` at `S10–S12`) | `[character]` genitive/attributive particle (`S10–S12`, `de`) |
| `#012` | R12 | `为` | `wèi` | `[character] to do, to accomplish, to take action` (`S0–S9` Classical `wéi`; `wèi` at `S10–S12`) | `for; for the sake of; because of` (`S10–S12`, `wèi`) |
| `#020` | R20 | `都` | `dōu` | `[character] metropolis; large city` (`S0–S4` `dū` / surname Du; `dōu` at `S5`) | `all; both` (`S5`, `dōu`) |
| `#028` | R28 | `要` | `yào` | `[character] to demand; to ask; to request` (`S0–S7` `yāo`; `yào` at `S8–S14`) | `to want; to need; will; should; must` (`S8–S14`, `yào`) |
| `#035` | R35 | `还` | `hái` | `[character] to return to a place; to go back to a place` (`S0–S5` `huán`; `hái` at `S6–S7`) | `still; yet; also` (`S6–S7`, `hái`) |
| `#086` | R87 | `更` | `gèng` | `[character] to change; to replace` (`S0–S7` `gēng` / night watch; `gèng` at `S8–S9`) | `more; even more; further` (`S8–S9`, `gèng`) |
| `#173` | R175 | `长` | `zhǎng` | `[character] long (of distance)` (`ipa=zhǎng` contradicts `S0` `cháng`; `zhǎng` starts at `S16`) | `ipa=cháng` matching `S0` (`long (of distance)`) |
| `#207` | R209 | `万` | `wàn` | `[character] only used in 万俟 (Mòqí)` (`Mò`, `S1` scorpion `chài`, `S2` dance; `wàn` at `S3`) | `myriad, ten thousand, 10000` (`S3`, `wàn`) |
| `#214` | R216 | `听` | `tīng` | `[character] laughing; smiling` (`S0–S1` archaic `yǐn`; `tīng` at `S2`) | `to listen; to hear` (`S2`, `tīng`) |
| `#260` | R262 | `东西` | `dōngxī` | `[noun] east and west; (metonymic, literary) direction` (`S0–S4` `dōngxī`; `dōngxi` at `S5`) | `thing; stuff; something` (`S5`, `dōngxi`) |
| `#348` | R352 | `干` | `gàn` | `[character] dry; moistureless; waterless; arid` (`S0–S33` `gān` from `乾`/`干`; `gàn` at `S37–S38`) | `to do; to work` (`S37–S38`, `gàn`, or align `ipa=gān`) |
| `#380` | R384 | `处` | `chù` | `[character] to reside; to live; to dwell` (`S0–S8` `chǔ` incl. `S3` virginity; `chù` at `S9–S12`) | `place; location; spot; department` (`S9–S11`, `chù`) |
| `#393` | R397 | `种` | `zhǒng` | `[character] a surname` (rare surname `Chóng`; `zhǒng` `seed; species; kind` at `S1–S5`) | `kind; sort; type; seed; species` (`S1–S5`, `zhǒng`) |
| `#490` | R494 | `台` | `tái` | `[character] original form of 怡 (yí, “happy, pleased”)` (`S0–S2` `yí`, `S3–S9` surname/variants; `tái` at `S10–S23`) | `table; platform; station; classifier for machines` (`S10–S22`, `tái`) |

#### B. Classical, paleographic, surname, or obscure homograph senses burying modern meanings (`38` entries)

Even when `entries.ipa` has the right reading, raw Wiktionary Chinese orders senses historically (Shuowen/Classical/archaic meanings first), pushing core modern Mandarin definitions down to `S1`–`S20`:

- `#002` `R2` **`是`**: `S0` `this; this thing` (`S0–S1` Classical demonstrative) ahead of `S2` `to be`.
- `#006` `R6` **`和`**: `S0` `peaceful; harmonious` (`S0–S8` incl. `S5` *to tie*, `S6` *ancient mouth organ*, `S7` *Japanese*, `S8` *surname*) ahead of `S9` `and`, `S10` `with`.
- `#010` `R10` **`也`**: `S0` `Particle used at the end of copular constructions involving a nominal predicate; to be` (`S0–S4` Classical final particles) ahead of `S5` `also; too; as well`.
- `#016` `R16` **`与`**: `S0` `to give; to offer` (`S0–S13` Classical verbs/cliques) ahead of `S14` `with`, `S18` `and (used to connect two nouns)`.
- `#019` `R19` **`就`**: `S0` `to approach; to move towards` (`S0–S8` Classical verb/literary senses) ahead of `S9` `at once`, `S11` `exactly; just`, `S12` `only`, `S13` `then`.
- `#026` `R26` **`会`**: `S0` `union; group; association` (`S4` *lid; cover*, `S7` *to copulate*) ahead of `S9` `to meet`, `S20` `to know how to; can`, `S22` `will; to be likely to`.
- `#037` `R37` **`个`**: `S0` `single; alone; individual` (`S0–S2` bound/literary senses) ahead of `S3` `Generic classifier for people or for things lacking specific classifiers`.
- `#039` `R39` **`后`**: `S0` `king; ruler; emperor` (`S1–S2` *queen; empress*, `S3` *surname*) ahead of `S4` `behind; rear; back`, `S5` `later; after; afterwards`.
- `#040` `R40` **`等`**: `S0` `to arrange bamboo slips neatly` (`S3` *Middle Chinese rime table division*) ahead of `S5` `and the like; etc.`, `S9` `to wait (for)`.
- `#041` `R41` **`但`**: `S0` `only` (Classical sense) ahead of `S1` `but; however; yet; still`.
- `#042` `R42` **`于`**: `S0` `to go to` (archaic Classical verb; `S2` *meaningless particle*, `S3` *surname*, `S5–S6` alt forms) ahead of `S7` `in; at; on`, `S9` `to`, `S10` `from`.
- `#047` `R47` **`并`**: `S0` `to be side by side; to be in a row` (Classical root) ahead of `S2` `Used before a negative for emphasis; actually; in fact`, `S3` `and; moreover; furthermore`.
- `#048` `R48` **`能`**: `S0` `a kind of bear` (`S1` *a mythological bear-like animal, with deer-like legs*) ahead of `S2` `able; capable`, `S3` `can; to be able to`.
- `#052` `R52` **`从`**: `S0` `to follow; to come after` (`S0–S3` Classical verbs) ahead of `S4` `from (a place or time); since`.
- `#061` `R62` **`时`**: `S0` `season` (Classical sense) ahead of `S1` `time (a duration)`, `S2` `time (the passing of time)`.
- `#072` `R73` **`之`**: `S0` `to go` (`S1` *to sprout; to come about*) ahead of `S3` `Genitive or attributive marker`.
- `#080` `R81` **`由`**: `S0` `cause; reason` (bound/literary noun) ahead of `S1` `from`, `S2` `by; through; via`.
- `#111` `R112` **`该`**: `S0` `to contain; to include` (`S1` *extensive; comprehensive; wide*, `S2` archaic) ahead of `S3` `should; ought to; need to; have to`, `S9` `the aforementioned`.
- `#123` `R124` **`已`**: `S0` `to stop; to finish` (Classical verb) ahead of `S1` `already; have done something`.
- `#128` `R129` **`当`**: `S0` `the sound of bells` (onomatopoeia) ahead of `S3` `to manage`, `S4` `to work as; to serve as`, `S6` `just at the time of`, `S12` `ought; should`.
- `#132` `R133` **`却`**: `S0` `to withdraw; to retreat` (`S0–S3` Classical verbs) ahead of `S4` `but; yet; however`.
- `#153` `R154` **`号`**: `S0` `name; alias` (`S1` *art name*, `S2` *to order*, `S3` *shop; store*) ahead of `S5` `number`, `S6` `day of the month.`.
- `#164` `R166` **`快`**: `S0` `pleased; happy` (`S1` *forthright*) ahead of `S2` `rapid; quick; speedy; fast`, `S5` `quickly`.
- `#243` `R245` **`岁`**: `S0` `Jupiter (planet)` (Classical astronomy) ahead of `S1` `year`, `S3` `age`, `S7` `Classifier for age: year old`.
- `#254` `R256` **`家`**: `S0` `stubborn, obstinate, intransigent` (obscure sense) ahead of `S1` `home`, `S2` `family; household`.
- `#257` `R259` **`约`**: `S0` `to bundle up; to bind` (`S1` *rope; cord*, `S2` *to restrain*) ahead of `S3` `to make an appointment`, `S5` `treaty; agreement`, `S17` `about; approximately`.
- `#259` `R261` **`者`**: `S0` `Used at the end of a command.` (archaic/vernacular imperative particle; `S1–S2` Classical) ahead of `S3` `-er; -ist; one who ...`.
- `#282` `R286` **`写`**: `S0` `to place; to displace; to relocate` (`S1` *to carry*, `S2` *to pour out*) ahead of `S3` `to write (with a pen, brush, etc.); to write down`.
- `#283` `R287` **`因`**: `S0` `to follow (e.g. a tradition)` (`S0–S7` Classical senses) ahead of `S8` `reason; cause`, `S9` `because; since`, `S10` `due to`.
- `#312` `R316` **`即`**: `S0` `to come near to eat` (paleographic etymon) ahead of `S6` `namely; that is; i.e.`, `S7` `promptly; quickly; immediately`.
- `#323` `R327` **`总`**: `S0` `to collect` (Classical gloss) ahead of `S1` `overall; altogether`, `S2` `always`.
- `#342` `R346` **`党`**: `S0` `a surname` (`S1` *used in 党項 (Dǎngxiàng)*) ahead of `S4` `party`, `S6` `the Communist Party of China`.
- `#352` `R356` **`达`**: `S0` `smooth` (Classical gloss) ahead of `S2` `to reach; to arrive at`, `S3` `to achieve; to attain`.
- `#390` `R394` **`每`**: `S0` `lush` (archaic Classical gloss) ahead of `S1` `every; each`.
- `#409` `R413` **`作`**: `S0` `to get up (from a place)` (`S1–S3` Classical senses) ahead of `S4` `to do; to perform`, `S6` `to make`, `S7` `to compose; to write`.
- `#433` `R437` **`经`**: `S0` `warp, a thread running lengthwise in a woven fabric` (textile etymon) ahead of `S1` `to go through; to experience`, `S2` `to control`, `S5` `Chinese classics`.
- `#458` `R462` **`连`**: `S0` `man-drawn carriage` (archaic Zhou etymon) ahead of `S1` `to link; to join; to connect`, `S6` `continuously`, `S13` `even; paradoxically`.
- `#477` `R481` **`仍`**: `S0` `to follow; to do the same as` (`S1–S3` Classical senses incl. `S3` *the eighth generation*) ahead of `S4` `still; yet`.

#### C. Truncated nested-list headers & Wiktionary non-gloss stubs (`3` entries)

| #Index | Rank | Word | Actual DB `S0` | Expected `S0` |
| --- | ---: | --- | --- | --- |
| `#104` | R105 | `吧` | `[character] Emphatic final particle; used at the end of a sentence to` (cut off mid-infinitive before `S1` *indicate a suggested action...* and `S2` *indicate a speculation.*) | Complete sentence-final particle definition (e.g., *Sentence-final modal particle indicating suggestion, request, or speculation*) |
| `#144` | R145 | `不会` | `[verb] Used other than figuratively or idiomatically: see 不, 會 /会.` (non-gloss stub ahead of `S1` *be unlikely; will not*) | `be unlikely; will not; to be unable to` |
| `#369` | R373 | `县` | `[character] A type of administrative division:` (dangling colon header ahead of `S1` *district; prefecture*, `S2` *county...*) | `county; administrative division below prefecture` |

---

### 2. Wrong Part of Speech (`wrong_pos`: 0 / 500)

`0` defects counted under the strict POS rubric:
- `0` entries have `NULL`, empty, or invalid POS tags, and `0` multi-character entries have a contradictory POS or proper-name hijack (`10 / 10` `[name]` entries are legitimate countries/cities: `#030 中国`, `#067 美国`, `#110 日本`, `#156 香港`, `#185 北京`, `#298 台湾`, `#339 上海`, `#394 英国`, `#459 韩国`, `#471 法国`).
- *(Structural note: All `202` single-character Han entries store `pos = 'character'` uniformly across all senses in `dictionary-zh.db`; `ReaderApp` resolves lexical POS at lookup time via `inferZhCharacterPos`. Also note Wiktionary tags `#174 一些` `some; a few; a little` and `#389 最大` `largest; biggest; greatest; maximum` as `noun`, which reflects Wiktionary Chinese entry layout rather than a homograph hijack.)*

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 0 / 500)

`0` defects in the 500 sampled entries (and `0` orphaned inflections, `0` inflections pointing to zero-sense entries, and `0` self-loop inflections across the entire `113,779`-row `inflections` table):
- All `500` sampled Simplified words resolve via `EXACT` match in `entries`.
- Spot-checking Traditional equivalents (`這 -> 这`, `為 -> 为`, `臺 -> 台`, `萬 -> 万`, `聽 -> 听`, `會 -> 会`, `發 -> 发`, `乾/幹 -> 干`) confirms `type='headword'` aliases win cleanly ahead of secondary rows.
- *(Non-blocking note: Exact-matched top-500 entries carry noisy incoming/outgoing Wiktionary `alternative` and `form` rows in `inflections`—e.g. `#001 的 -> 咧 / 菂 / ㄟ`, `#014 这 -> 媸 / 遮`, `#024 吗 -> 马`, `#067 美国 -> 美蒋`, `#298 台湾 -> 逮丸郎`—but `EXACT` lookup masks them for Simplified tokens.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0` defects found across all `500` sampled entries. Every sampled headword is a genuine Mandarin Chinese word with valid Mandarin pinyin in `entries.ipa` (zero tone-number systems, zero Jyutping/Cantonese-only readings) and valid English definitions.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0` encoding defects found in `entries.word`, `entries.ipa`, `entries.etymology`, `senses.gloss`, or `inflections` across all `500` sampled entries:
- Verified in SQLite that `#077 做` (`entries.etymology`: `"written ⿰作攵"`) and `#137 爱` (`entries.etymology`: `"Originally written as 㤅... turned the original phonetic 旡 into ⿱爫冖"`, with valid CJK Extension A `㤅` `U+3905` and Extension B `𢙴` `U+22674`) use standard Unicode Ideographic Description Characters (`U+2FF0` `⿰`, `U+2FF1` `⿱`) intentionally as glyph-decomposition notation—neither PUA codepoints nor corrupt text. Zero IDC/PUA characters appear in `entries.word` (`0` DB-wide) or in any top-500 `senses.gloss`.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-zh.txt` (`4,896` Simplified Han tokens from `wordfreq`).
- **Raw top-500 coverage:** **99.2%** (`496 / 500` resolved via `EXACT`, `0` via `INFL`, `4` unresolved).
- **Unresolved token breakdown (`4`):**
  1. **Genuine missing entry (`1`):** `R58 着` (core Mandarin continuous aspect particle `zhe`). In `dict-zh-2026-11-13b`, neither `entries` nor `inflections` contains `着` (Traditional `著` exists only with `ipa=zhù` and `zhù`-senses; fixed later in `ReaderApp` via `curated-entries/zh.json` and `chineseZheStage`).
  2. **Transparent two-word syntactic collocations (`3`):** `R159 这种` (`这 + 种`, *this kind*), `R273 两个` (`两 + 个`, *two [classifier]*), `R282 这是` (`这 + 是`, *this is*) — multi-morpheme `wordfreq`/jieba tokens segmented at runtime by the reader rather than lexical gaps.

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`zh_sense_ranked` missing from `meta`; `ranked_entries = 0` across all `147,050` entries).
- **Relational integrity:** `0` zero-sense entries, `0` empty glosses, `0` null POS rows, `0` orphaned inflections, `0` inflections pointing to zero-sense entries, and `0` self-loop inflections.
- **Inflection tag health:** `0` `table-tags`/`inflection-template` rows, `360` `form` / `error-unrecognized-form` rows (e.g. `美蒋`, `逮丸郎`, `投融资`), and `2` numeric-stub lemmas (`減一 -> -1`, `減1 -> -1`).
- **Full-DB encoding scan:**
  - `entries.etymology:pua_or_idc`: `34` rows (all `34` are intentional Unicode IDC glyph decompositions, `0` PUA)
  - `entries.etymology:control_or_invisible`: `36` rows (`102` `U+2060` WORD JOINER characters around IPA slashes + `1` `U+202C` POP DIRECTIONAL FORMATTING)
  - `entries.etymology:wiki_markup`: `1` row (`太空油`)
  - `senses.gloss:wiki_markup`: `7` rows (`落`, `世界语`, `爱斯不难读`, `万国新语`, `肋间内肌`, `希望语`, `用在刀刃上`)
  - `senses.gloss:pua_or_idc`: `7` rows (all `7` are intentional IDCs like `⿰亻革家人`, `0` PUA, `0` in top 500)
  - `inflections.form:control_or_invisible`: `1` row (`‬眤 -> 𥍉` with stray `U+202C`)
- **Full-DB junk scan:** `3,506` `entries.non_target_script` (chiefly CJK Extension B–G astral ideographs like `𫝈`, `𠉂` outside the BMP regex, plus Latin/Bopomofo entries), `136` `entries.punct_or_digit_only` (`0`, `1`, `™`, `69`, `×`), `22` `senses.boilerplate` (`See ...` / `see above`), and `13` `senses.stub_lt2` (`12` single-letter `"I"` glosses + `芉: "."`).

---

## Actionable Recommendations

1. **Rebuild and re-pin `dict-zh` from current `build-dictionary.ts` (`zh_sense_ranked = 1` + `curated-entries/zh.json`):** Shipping a new `zh` dictionary release with the already-implemented `zhBuildSenseTier` + `ZH_PREFERRED_SENSE_PATTERNS` build-time ranking and `curated-entries/zh.json` will immediately resolve missing `R58 着` and fix `S0` on high-frequency ranked entries (`的`, `是`, `和`, `也`, `为`, `与`, `就`, `都`, `会`, `要`, `还`, `个`, `后`, `等`, `但`, `于`, `并`, `能`, `从`, `时`, `之`, `由`, `更`, `该`, `已`, `当`, `却`, `号`, `快`, `万`, `听`, `岁`, `家`, `约`, `者`, `东西`, `写`, `因`, `即`, `总`, `达`, `每`, `作`, `经`, `连`, `仍`, `台`).
2. **Fix `scripts/zh-readings.json` for `长` (`cháng` vs `zhǎng`) and align `S0` with dominant `ipa` on `干` / `处` / `东西`:** Override `长 -> cháng` in `scripts/zh-readings.json` (or `curated-entries/zh.json`) so `entries.ipa` matches `S0` (`long (of distance)`) and modern Mandarin frequency; ensure `ZH_PREFERRED_SENSE_PATTERNS` or build-time sorting also covers `党` (demote `surname` below `party`), `种` (demote `surname` below `kind/seed`), and `东西` (`ipa=dōngxi` with `thing; stuff` at `S0`).
3. **Merge or filter truncated parent headers (`吧`, `县`) and Wiktionary non-gloss boilerplate (`不会`):** In `scripts/build-dictionary.ts`, filter `^Used other than figuratively or idiomatically:` stubs (`#144 不会`) and merge or drop nested-sense parent lines ending in `:` (`#369 县`) or dangling `to` (`#104 吧`) before writing `senses`.
4. **Strip `U+2060`/`U+202C` and leftover wiki markup at build time:** Strip stray `U+2060` (`36` etymologies) and `U+202C` (`1` etymology, `1` inflection) during extraction and clean the `7` `senses.gloss` / `1` `entries.etymology` rows containing unexpanded `[[...]]` / `{{...}}` markup.
