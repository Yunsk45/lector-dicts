# Japanese (`ja`) Dictionary Quality Audit

- **Language:** Japanese (`ja`)
- **Release tag:** `dict-ja-2026-11-13`
- **SHA-256:** `ea9cc8a53bf254f5507cfc7036b81bab5f262c2dce3d0e151110b6dc8c8a6ce6`
- **File size:** 80.29 MB
- **Source:** Wiktionary (English edition), extracted by wiktextract and published by `kaikki.org` (dump date `2026-10-30`, CC BY-SA 4.0)
- **Database scale:** `91,957` entries · `147,003` senses · `624,069` inflections · `50,437` related forms · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-ja.txt` (cutoff rank `R551`; `476` resolved via `EXACT` match and `24` via `INFL` lookup)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **96 / 500** | Distinct sampled entries with ≥1 defect (`46` overlap Cat 1+2; `4` overlap Cat 1+3; `1` overlap Cat 1+5) |
| **Sample defect rate** | **19.20%** (`19.2%`) | 95% Wilson CI: **[15.99%, 22.88%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **83 / 500** (`16.60%`) | `44` `[syllable]` hijacks + `39` lexical, kanji-etymon, reading-mismatch, or dangling-colon `S0` hijacks |
| 2. `wrong_pos` | **48 / 500** (`9.60%`) | `44` `[syllable]` POS hijacks on kana words + `4` bound `affix`/`prefix` hijacks (`事`, `たく`, `いく`, `次`) |
| 3. `broken_lemma_or_inflection_link` | **15 / 500** (`3.00%`) | `11` wrong winning `INFL` lemmas (`rowid`/historical-kana/canonical collisions) + `4` missing `form-of` targets |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-leak, boilerplate-only, or non-kana garbage-IPA entries in sample |
| 5. `encoding_problem` | **1 / 500** (`0.20%`) | Unstripped triple-bracket wiki markup (`[[[noun]]]`, `[[[collective noun]]]`) in `#193 どこ` |
| **Top-500 raw coverage** | **94.2%** (`471 / 500`) | `435` exact hits, `36` inflection hits, `29` unresolved (`21` clipped stems + `8` kanji-only lemmas) |

---

## Methodology & Sampling Notes

- **Sampling:** Evaluated all `500` lines (`#001` `の` at `R1` through `#500` `地` at `R551`) of `/tmp/lector-dict-audit/bundles/ja-top500.txt`, drawn sequentially from `scripts/coverage-corpus-ja.txt` (`4,809` kana/kanji tokens from `wordfreq-ja`, Latin tokens excluded), skipping `51` duplicate/unresolved tokens up to cutoff `R551`. In the sampled set, `476` resolved via `EXACT` match in `entries` and `24` via `INFL`.
- **Direct SQLite inspection:** Every sampled entry was inspected line-by-line, and all multi-POS entries, single-kana entries, single-kanji entries, `entries.ipa` kana readings, `form-of` targets, `etymology` fields, `related_forms`, and all outgoing `inflections` rows ordered by `(e.rank IS NULL), e.rank, i.rowid` were inspected read-only in `/tmp/lector-dict-audit/dbs/dictionary-ja.db`.
- **Automated flag calibration (`FLAGS` treated as hints only):**
  - **`FORM_OF_MISSING_TARGET` (`4` flagged):** All `4` (`#027 てる -> ている`, `#159 とき -> ておき`, `#305 でる -> でいる`, `#323 ちゃう -> 〜てしまう`) genuinely fail target resolution in `entries` and are counted under Category 3 (`#159 とき` also omits `"time, when (時)"` under Category 1).
  - **`PROPER_NOUN_S0` (`3` flagged):** `#080 日本` (`Japan`), `#220 東京` (`Tokyo`), and `#270 アメリカ` (`America`), plus unflagged `#361 中国` (`China`), are genuine top-500 country/city proper names and are excluded. Conversely, unflagged `#411 大阪` opens with a dangling colon parent header (`[name] a placename, especially:`) and is flagged under Category 1.
  - **`ENCODING:wiki_markup` (`1` flagged):** `#193 どこ` genuinely has `[[[noun]]]` and `[[[collective noun]]]` in `S1`/`S2` (plus a dangling colon header at `S0`) and is counted under Categories 1 and 5.
  - **Valid single-kanji `[character]` entries & `combining_form` / corpus fragments excluded:** Following Wiktionary CJK conventions (matching `extract.ts`'s `lang !== 'ja'` exemption for `LETTER_OR_CHAR_S0`), single-kanji entries whose `S0:[character]` gloss accurately expresses the primary modern meaning (e.g., `#056 見`, `#061 何`, `#071 一`, `#075 今`, `#076 方`, `#089 前`, `#096 目`, `#100 話`, `#112 円`, `#113 後`, `#118 二`, `#134 万`, `#171 三`, `#177 僕`, `#178 力`, `#188 子`, `#189 車`, `#194 男`, `#203 女`, `#238 新`, `#249 感`, `#251 顔`, `#256 声`, `#265 頭`, `#274 心`, `#275 高`, `#298 町`, `#317 型`, `#330 曲`, `#351 得`, `#357 約`, `#375 外`, `#382 法`, `#422 音`, `#426 全`, `#441 道`, `#442 風`, `#451 無`, `#467 花`, `#486 形`, `#500 地`) are treated as valid. Valid grammatical `prefix`/`suffix`/`affix` tokens (`#021 ます`, `#044 よう`, `#048 たい`, `#051 的`, `#062 れる`, `#073 さん`, `#084 られる`, `#123 大`, `#135 来`, `#145 化`, `#146 第`, `#161 系`, `#183 ちゃん`, `#195 間`, `#196 せる`, `#208 位`, `#223 べき`, `#284 超`, `#325 らしい`, `#345 達`, `#402 初`, `#410 向け`, `#479 なきゃ`, `#499 まい`) and corpus orthographic fragments whose sole lexical sense is their character/combining behavior (`#085 ー`, `#218 ノ`, `#226 っ`, `#478 ち`) are likewise excluded.
  - **Close lexical polysemy excluded:** `#055 月` (`the Moon` before `month`), `#058 中` (`middle` before `during`), `#124 性` (`nature` before `gender`), `#151 市` (`market` before `city`), `#181 今日` (`こんにち` before `きょう`), `#216 ただ` (`ordinary` before `only`/`free`), `#217 わけ` (`conclusion` before `reason`), `#239 生` (`raw/fresh` before `life`), `#243 しまう` (`close` before `finish`/`end up`), `#291 部` (`copies` before `division`), `#311 すごい` (`horrible` before `amazing`), `#314 体` (`counter` before `body`), `#347 つい` (`just now` before `inadvertently`), `#354 画像` (`portrait` before `electronic image`), `#389 友達` (`plural of 友: friends` before `friend`), and `#498 ねー` (`adj` `ねえ` before missing `intj`) represent valid modern meanings or minor ordering differences and are excluded from defect counts.
  - **Build-vs-runtime note:** While `ReaderApp` mitigates several of these defects at runtime (`languages/lead-senses.ts` overrides `本`, `は`, `に`, `で`, `と`, `だ`, `な`, `ね`, `さ`, `じゃ`, `いく`, `たち`, `くらい`, `など`, `てる`, `とき`; `kanaSpellingStage` resolves kana-only words ahead of `inflections`; `analyserReading` overrides single-kanji `ipa`), this audit evaluates the shipped SQLite artifact `dict-ja-2026-11-13` directly.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 83 / 500)

Eighty-three sampled entries fail at `sort_order = 0` or have an `entries.ipa` reading directly contradicting `S0`:

#### 1a. `[syllable]` Gojūon Hijacks on Top-500 Hiragana Words (`44 / 500`)

Unlike `pos = 'romanization'` (which `build-dictionary.ts` strips via `skipPos`), Wiktionary's `Syllable` entries (`"The hiragana syllable X (x). Its equivalent in katakana is ... It is the Nth syllable in the gojūon order..."`) remain in `entries` and sit at `sort_order = 0` ahead of every core Japanese particle, copula, auxiliary verb, stem, and honorific prefix (`42` have lexical senses buried at `S1+`, while `#041 お` and `#110 ご` lack their honorific prefix senses completely):

- **Core particles (`20`):** `#001 の` (`S1` genitive), `#002 に` (`S1` dative/locative), `#004 は` (`S1` topic), `#005 が` (`S1` subject), `#007 を` (`S1`/`S2` accusative), `#008 で` (`S1` locative/instrumental), `#010 と` (`S1` with/and/quoting), `#011 な` (`S1`–`S4` intj/copula/prohibitive), `#013 も` (`S1` also/too), `#015 か` (`S1` question), `#020 よ` (`S1` emphatic), `#022 さ` (`S2`/`S3` `-ness`/particle), `#026 ね` (`S1` confirmation), `#032 や` (`S1` and/or), `#040 ば` (`S1` conditional), `#067 わ` (`S1` emphatic), `#070 へ` (`S1` toward), `#122 ぞ` (`S1` emphatic), `#143 つ` (`S1`/`S6` suffix/counter `-tsu`), `#244 ぜ` (`S1` emphatic).
- **Copula, auxiliaries, contractions, & verb stems (`19`):** `#003 て` (`S1` conjunctive `-te`), `#006 た` (`S1` past), `#009 し` (`S1`/`S7` conjunctive/`する` stem), `#014 だ` (`S1`/`S2` copula `to be`), `#016 ん` (`S1`/`S3` negative/contraction of `の`), `#025 れ` (`S2` `れる` stem), `#029 う` (`S1` volitional), `#030 い` (`S1+` particle / `いる` stem), `#045 じゃ` (`S1` contraction of `では`), `#077 き` (`S1` past / `来る` stem), `#078 せ` (`S1` rapids / `する` stem), `#104 ず` (`S1` negative `-zu`), `#111 み` (`S1`/`S7` `-ness`/`見る` stem), `#133 ら` (`S1` `る` stem / plural `-ra`), `#268 こ` (`S1` `此` / `来る` stem), `#334 す` (`S1`/`S3` vinegar / `する`), `#335 ちゃ` (`S1` contraction of `ては`), `#435 く` (`S2` `来る` / suffix), `#480 る` (`S1`/`S2` progressive/verb suffix).
- **Interjections, nouns, & missing honorific prefixes (`5`):** `#041 お` (sole sense `[syllable]`; missing honorific prefix `お-`), `#097 え` (`S1` particle; missing `え` intj / `得る` stem), `#110 ご` (sole sense `[syllable]`; missing honorific prefix `ご-` / `五`), `#191 あ` (`S1` `Ah! Oh!`), `#261 ま` (`S1`–`S7` `間` interval/room/time).

#### 1b. Lexical, Kanji-Etymon, Reading-Mismatch, & Dangling-Header Hijacks (`39 / 500`)

| #Index | Corpus Rank | Word | Actual (`S0` / `ipa`) | Expected (`S0` / `ipa`) |
| --- | ---: | --- | --- | --- |
| `#012` | 12 | `ない` | `[suffix] used to form derivative -i adjectives... having that quality` (`S1` `nonexistent`, `S10` negative) | `[adj]` / `[suffix]` nonexistent; not, don't |
| `#033` | 33 | `日` | `ipa=にち`; `[noun] short for 日曜日 (nichiyōbi): Sunday` (`S1`/`S2` day counter, `S8`/`S11` sun/day) | `[noun]` / `[counter]` day; sun; day counter |
| `#035` | 36 | `まし` | `[pron] 汝: second person pronoun; you` (sole sense; omits `ます` stem and `増し`) | `[suffix]` continuative stem of `ます` (polite auxiliary) |
| `#069` | 72 | `もの` | `[particle] indicates a reason or cause; because` (`S0`–`S2` particle only; omits noun `物`/`者`) | `[noun]` thing, object; person (`物`/`者`) |
| `#082` | 87 | `など` | `[adv] how, in what way` (archaic interrogative ahead of `S1:[particle] 等: for example, etc.`) | `[particle]` and so on, etc., things like (`等`) |
| `#090` | 97 | `気` | `ipa=き`; `[character] breath` (Classical Chinese root ahead of `S3`/`S4`/`S8` spirit, mood, feeling) | `[character]` / `[noun]` spirit, mind, feeling, mood |
| `#103` | 111 | `出` | `ipa=しゅつ`; `[noun] being from a certain place` (`で` sense contradicting `ipa=しゅつ`, ahead of `S1` exiting) | `[noun]` / `[verb]` coming out, exiting; stem of `出る` |
| `#117` | 125 | `たち` | `[verb] stem or continuative form of たつ` (`S1` `nature`; omits plural suffix `達` `-tachi`) | `[suffix]` pluralizing suffix for people (`達` `-tachi`) |
| `#126` | 134 | `回` | `ipa=まわり`; `[character] turn` (`ipa` ships kun'yomi `まわり` instead of `かい`) | `ipa=かい` matching `[character]` / `[counter]` turn, times |
| `#139` | 148 | `本` | `ipa=もと`; `[counter] blades of grass and tree trunks` (`S1` falcons, `S2` `元`; `book` at `S7`) | `[noun]` book / `[counter]` cylindrical objects (`ipa=ほん`) |
| `#154` | 165 | `おり` | `[noun] cage; cell` (rare `檻` ahead of `S4` occasion/time and `S5` stem of `おる`) | `[verb]` continuative stem of `おる` / occasion (`折`) |
| `#159` | 173 | `とき` | `[verb] contraction of ておき (-te oki...)` (sole sense; omits `時` `time, when`) | `[noun]` time, when, occasion (`時`) |
| `#160` | 174 | `度` | `ipa=たび`; `[character] degrees` (`ipa=たび` [`time` at `S2`/`S4`] contradicts `S0` `degrees` [`ど`]) | Align `S0` and `ipa`: time(s) (`たび`/`ど`) or degrees (`ど`) |
| `#169` | 183 | `くらい` | `[adj] dark, dim` (`暗い` ahead of `S2:[adv] about, approximately` and `S4` grade/degree) | `[particle]` / `[adv]` about, approximately |
| `#174` | 188 | `たく` | `[affix] 啄: (on'yomi, only used in compounds) to peck at something` (`S0`–`S6` affixes; omits `-たい` adv.) | `[suffix]` / `[adj]` adverbial of `たい` (`want to`) or `炊く` |
| `#193` | 208 | `どこ` | `[pron] indefinite interrogative pronoun:` (dangling bare colon parent header before `S1` `where...`) | `[pron]` where; what place |
| `#198` | 214 | `出来` | `ipa=しゅったい`; `[noun] occurrence, happening` (literary `しゅったい` omits `でき` = stem of `出来る`) | `[verb]` / `[noun]` `でき`: stem of `出来る` (`can do; ready`) |
| `#199` | 215 | `所` | `ipa=しょ`; `[counter] places` (`S1` passive prefix; core noun `ところ` `place` at `S3`/`S12`) | `[noun]` place, spot, point, moment (`ipa=ところ`) |
| `#206` | 224 | `いく` | `[prefix] 生, 活: vigorous, lively, powerful` (`S1` `幾`, `S2` `生く`; omits `行く` `to go`) | `[verb]` to go (kana spelling of `行く`) |
| `#231` | 254 | `君` | `ipa=きみ`; `[character] king, lord, ruler` (monarchical senses `S0`–`S9` ahead of `S10` `you`, `S13` `-kun`) | `[pron]` you (`きみ`) / `[suffix]` `-kun` (`くん`) |
| `#271` | 297 | `代` | `ipa=しろ`; `[noun] substitution` (`S1` price, `S2` `shiro` land unit; `だい` `era/fee` at `S4`–`S11`) | `[noun]` / `[suffix]` generation, era, fee (`ipa=だい`) |
| `#273` | 299 | `彼` | `ipa=か`; `[pron] distal demonstrative... that, yon` (archaic `か` ahead of `S1`/`S2` `かれ` `he; boyfriend`) | `[pron]` he, him; boyfriend (`ipa=かれ`) |
| `#297` | 324 | `大丈夫` | `ipa=だいじょうぶ`; `[noun] a man of class; a great man` (archaic noun ahead of `S1:[adj] all right; okay`) | `[adj]` all right, okay, fine, safe |
| `#300` | 327 | `奴` | `ipa=NULL`; `[character] slave, servant` (missing reading `やつ` and archaic gloss ahead of `S1` `thing/person`) | `[character]` / `[noun]` guy, fellow, thing (`ipa=やつ`) |
| `#310` | 339 | `見え` | `ipa=みえ`; `[noun] alternative form of 見栄 (mie)` (`vanity` ahead of `S1` stem of `見える` `to be seen`) | `[verb]` stem/continuative of `見える` (`to be seen; look`) |
| `#324` | 353 | `はず` | `[noun] nock; the grooves that hold a bowstring on a bow` (`S0`–`S1` archery term ahead of `S2` `expected/should`) | `[noun]` expectation; ought to, supposed to (`筈`) |
| `#331` | 360 | `漫画` | `ipa=まんが`; `[noun] a drawing or painting made... such as those by Hokusai` (ahead of `S2` `comic`) | `[noun]` comic, manga, cartoon |
| `#359` | 391 | `ほう` | `[intj] indication of excitement, surprise...` (sole sense; omits `方` `way, side, comparison`) | `[noun]` direction, side, way; comparison (`方`) |
| `#363` | 395 | `先生` | `ipa=せんせい`; `[noun] an elder` (`S1` `a scholar`, ahead of `S2` `a teacher or a professor`) | `[noun]` teacher, professor, doctor; master (`sensei`) |
| `#368` | 401 | `なし` | `[verb] stem or continuative form of なす` (sole sense; omits `無し`/`ない` `none, without`) | `[adj]` / `[noun]` none, non-existent, without (`無し`) |
| `#380` | 414 | `枚` | `ipa=ひら`; `[noun] thin and flat object` (rare `ひら` ahead of `S1:[counter] counter for flat and thin objects` [`まい`]) | `[counter]` counter for flat, thin objects (`ipa=まい`) |
| `#381` | 415 | `機` | `ipa=き`; `[character] loom` (etymon ahead of `S1` `machine`, `S2` `opportunity`, `S3` `a machine`, `S11` `airplane`) | `[character]` / `[noun]` machine, device; airplane; opportunity |
| `#386` | 420 | `やり` | `[noun] 槍: spear, lance` (ahead of `S1:[verb] stem or continuative form of やる (to do)`) | `[verb]` continuative stem of `やる` (`to do`) |
| `#411` | 451 | `大阪` | `ipa=おおさか`; `[name] a placename, especially:` (dangling colon header before `S1` `大阪府` and `S2` `大阪市`) | `[name]` Osaka (major Japanese city and prefecture) |
| `#436` | 477 | `せい` | `[verb] Alternative imperative of する` (sole sense; omits high-frequency noun `所為` `fault, cause, reason`) | `[noun]` fault, cause, reason (`所為`) |
| `#460` | 507 | `口` | `ipa=く`; `[noun] the mouth` (`entries.ipa` holds obscure bound reading `く` instead of standard `くち`) | `ipa=くち` matching `[noun]` the mouth |
| `#469` | 518 | `すべて` | `[verb] conjunctive form of 統べる (suberu)` (sole sense; omits `全て` `all, everything, entirely`) | `[adv]` / `[noun]` all, everything, entirely (`全て`) |
| `#485` | 535 | `屋` | `ipa=や`; `[character] roof` (Classical root ahead of `S1` dwelling, `S2` vendor, `S6:[suffix] shop`) | `[character]` / `[suffix]` shop, store; vendor; house |
| `#496` | 547 | `際` | `ipa=さい`; `[character] edge; verge; side (きわ)` (explicitly specifies `きわ`, contradicting `ipa=さい` [`S1`/`S5` `time; occasion`]) | `[character]` / `[noun]` time; occasion; when (`ipa=さい`) |

---

### 2. Wrong Part of Speech (`wrong_pos`: 48 / 500)

Zero entries in the sample (or full DB) have `NULL`, empty, or invalid POS tags, and entries whose `S0` is a valid lexical homograph (`adj`/`adv`/`noun`/`verb`/`particle`/`pron`) are counted under Category 1 only per the POS rubric. All `48` Category 2 violations stem from non-lexical POS tags (`syllable`, `affix`, `prefix`) occupying `S0` on top-500 function and content words:

- **44 `[syllable]` hijacks:** The `44` top-500 hiragana words listed in Section 1a (`#001 の` through `#480 る`) carry `S0.pos = 'syllable'` instead of `particle`, `verb`, `suffix`, `conj`, `intj`, `prefix`, `counter`, or `noun`.
- **4 bound `affix`/`prefix` hijacks on top-500 words:**

| #Index | Corpus Rank | Word | Actual (`S0.pos` & `S0.gloss`) | Expected (`S0.pos`) |
| --- | ---: | --- | --- | --- |
| `#102` | 110 | `事` | `affix` (`ipa=じ`; `thing` — omits standalone noun `こと`) | `noun` (`ipa=こと`) |
| `#174` | 188 | `たく` | `affix` (`啄: (on'yomi, only used in compounds) to peck at something`) | `suffix` / `adj` / `verb` |
| `#206` | 224 | `いく` | `prefix` (`生, 活: (attaches to nouns) vigorous, lively, powerful`) | `verb` (`行く`) |
| `#210` | 229 | `次` | `affix` (`ipa=し`; `next, secondary` — rare reading `し` ahead of standalone `[noun]` `つぎ` at `S7`) | `noun` (`ipa=つぎ`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 15 / 500)

There are `0` orphaned `inflections` rows, `0` `inflections` rows pointing to zero-sense entries, and `0` self-loop inflections in the sample (and full DB). However, **15 sampled entries** fail lemma or `form-of` resolution:
- **Unranked `rowid` / `hiragana,historical` / `canonical` collisions (`9`):** With `entries.rank = NULL`, `selectInflectionLemma` resolves collisions solely by insertion `rowid`, allowing historical kana spellings (`緒`, `酉`, `猿`, `勢`), script-folded katakana onomatopoeia (`チャッ`), dialectal variants (`だす`), or homophonous verb forms (`照る`, `来る`, `吐く`, `書く`) to defeat the true lemmas (`する`, `言う`, `ます`, `でしょう`, `くれる`, `付ける`, `掛ける`, `ちゃう`).
- **Missing kana-to-kanji `inflections` links (`2`):** `#229 うち` resolves to `打つ` (`to hit`) instead of `内` (`ipa=うち`), and `#469 すべて` resolves exclusively to `統べる` (`to rule`) instead of `全て`.
- **Missing `form-of` targets (`4`):** `#027 てる -> ている`, `#159 とき -> ておき`, `#305 でる -> でいる`, and `#323 ちゃう -> 〜てしまう` (unstripped `〜`).

| #Index | Corpus Rank | Word | Actual Winning Link / Target | Expected Lemma / Target |
| --- | ---: | --- | --- | --- |
| `#027` | 27 | `てる` | `FORM_OF` target `ている` missing from `entries`; `inflections rowid=80315 -> 照る` (`to shine`) | `ている` (`て` + `いる`), not `照る` |
| `#035` | 36 | `まし` | `inflections rowid=12150 -> 猿 (hiragana,historical)` (`[character] monkey`) ahead of `ます` (`rowid=12151`) | `ます` (`continuative`) |
| `#093` | 100 | `でしょ` | `inflections rowid=130637 -> だす (imperfective)` (`synonym of です`; `S1 needlefish`) | `でしょう` / `です` |
| `#101` | 109 | `くれ` | `inflections rowid=6546 -> 来る (hypothetical)` ahead of `くれる (stem)` (`rowid=6548`) | `くれる` (`imperative` / `stem`) |
| `#159` | 173 | `とき` | `FORM_OF` target `ておき` missing from `entries`; `inflections rowid=21058 -> とく` | `時` (`noun: time`) / `ておく` |
| `#170` | 184 | `緒` | `INFL(しよ)` `rowid=13201 -> 緒 (hiragana,historical)` (`[noun] string, cord, thong`) | `する` (`しよ` = volitional stem) |
| `#205` | 223 | `酉` | `INFL(いう)` `rowid=621 -> 酉 (hiragana,historical)` (`[character] "sake" radical`) ahead of `言う` (`rowid=622`) | `言う` (`to say`) |
| `#229` | 252 | `打つ` | `INFL(うち)` `rowid=28433 -> 打つ (continuative)` (`to hit, beat`) due to missing `内` kana alias | `内` (`inside, among, home`) |
| `#285` | 311 | `つけ` | `inflections rowid=32321 -> 吐く (hypothetical)` (`to spew, spit out`) ahead of `付ける` (`rowid=32322`) | `付ける` (`stem` / `continuative`) |
| `#305` | 332 | `でる` | `FORM_OF` target `でいる` missing from `entries`; `inflections rowid=69804 -> 出る` | `でいる` (`で` + `いる`) |
| `#322` | 351 | `書く` | `INFL(かけ)` `rowid=27757 -> 書く (hypothetical)` ahead of `掛ける (imperfective)` (`rowid=27759`) | `掛ける` (`imperfective` / `stem`) |
| `#323` | 352 | `ちゃう` | `FORM_OF` target `〜てしまう` missing from `entries` (`てしまう` exists without leading `〜`) | `てしまう` (strip leading `〜`) |
| `#346` | 378 | `チャッ` | `INFL(ちゃっ)` `rowid=572816 -> チャッ (canonical)` (`A sharp metallic sound`) | `ちゃう` / `てしまう` |
| `#436` | 477 | `せい` | `inflections rowid=8755 -> 勢 (hiragana,historical)` (`[character] forces`) instead of `する` / `所為` | `所為` / `する` |
| `#469` | 518 | `すべて` | `inflections rowid=187082 -> 統べる (conjunctive)` (`to dominate, control, rule`) | `全て` (`all, everything`) |

*(Note: Many non-inflected headwords in the sample also carry noisy incoming `hiragana,historical` or homophonous `inflections` rows masked by `EXACT` match—for example `#002 に -> ぬ`, `#004 は -> ふ`, `#005 が -> 駕`, `#007 を -> 悪`, `#010 と -> 音`, `#040 ば -> 赤の広場`, `#106 かも -> 氈`, `#313 もん -> 紋`, `#324 はず -> ふ`, and `#384 いえ -> 言う`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled token corresponds to a real Japanese word, grammatical particle/auxiliary, inflected form, or corpus orthographic unit (`ー`, `っ`, `ノ`, `ち`), with zero foreign-language leaks, boilerplate-only entries, or non-kana garbage in `entries.ipa`.

---

### 5. Encoding Problems (`encoding_problem`: 1 / 500)

Zero encoding problems appear in `entries.word`, `entries.ipa`, `entries.etymology`, `inflections`, or `related_forms` across the 500 sampled entries (all `500` keys are valid NFC UTF-8). One sampled entry contains unexpanded triple-bracket wiki markup in `senses.gloss`:

| #Index | Corpus Rank | Word | Actual | Expected |
| --- | ---: | --- | --- | --- |
| `#193` | 208 | `どこ` | `senses[1].gloss` contains `[[[noun]]]` and `senses[2].gloss` contains `[[[collective noun]]]` (`ENCODING:wiki_markup`) | Clean plain-text glosses stripped of `[[[...]]]` markup |

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-ja.txt` (`4,809` kana/kanji tokens from `wordfreq-ja`; Latin tokens excluded).
- **Raw top-500 coverage:** **94.2%** (`471 / 500` resolved: `435` `EXACT` headword hits, `36` `INFL` hits, `0` fallback hits).
- **Unresolved tokens (`29`):**
  1. **Clipped euphonic/polite conjugation stems (`21`):** `wordfreq-ja` morphological tokenization splits off trailing `た`/`て`/`ない`/`う` from onbin or polite stems (`R35 なっ -> なる`, `R86 やっ -> やる`, `R88 思っ -> 思う`, `R90 なかっ -> ない`, `R104 言っ -> 言う`, `R139 行っ -> 行く`, `R153 でし -> です`, `R196 持っ -> 持つ`, `R218 使っ -> 使う`, `R231 しまっ -> しまう`, `R238 ましょ -> ます`, `R241 入っ -> 入る`, `R255 いっ -> いく/行く`, `R275 知っ -> 知る`, `R276 聞い -> 聞く`, `R334 作っ -> 作る`, `R363 買っ -> 買う`, `R437 よかっ -> 良い`, `R443 書い -> 書く`, `R481 待っ -> 待つ`, `R498 良かっ -> 良い`). All base lemmas exist in `entries` and are resolved at runtime by `ReaderApp`'s `japaneseAnalyserStage`.
  2. **Kana-only words stored only under kanji (`8`):** `R159 ところ -> 所`, `R171 まだ -> 未だ`, `R209 なん -> 何`, `R222 あと -> 後`, `R430 ダメ -> 駄目`, `R446 さらに -> 更に`, `R487 たくさん -> 沢山`, `R490 もちろん -> 勿論`. All `8` kanji lemmas exist in `entries` without kana `inflections` rows (`7` hiragana forms are recovered at runtime by `ReaderApp`'s `kanaSpellingStage`).
- **Estimates:** `raw_unresolved = 29`, `genuine_missing_estimate = 0`, `agglutinative_or_clitic_estimate = 29`.
- **Sample IPA coverage:** `295 / 500` (`59.0%`) carry `entries.ipa`: all `204` pure-kana entries intentionally leave `ipa = NULL`, and `295 / 296` (`99.7%`) kanji-containing entries carry kana furigana (`#300 奴` is the sole kanji entry in the sample with `ipa = NULL`), though `14` kanji entries exhibit rare/mismatched readings (`日`, `事`, `出`, `出来`, `所`, `次`, `代`, `彼`, `本`, `枚`, and direct `ipa`-vs-`S0` contradictions on `回`, `度`, `口`, `際`).

---

## Full-DB Structural & Encoding Health

- **Schema & ranking:** `hasLemmaVariants = false`, `hasSourceWord = false`, `hasMarked = false`, `sensesRanked = false` (`ranked_entries = 0` across all `91,957` entries).
- **Referential integrity:** `0` zero-sense entries, `0` empty glosses, `0` `NULL`/empty POS rows, `0` orphaned `inflections`, `0` `inflections` pointing to zero-sense entries, and `0` self-loop `inflections`.
- **POS distribution highlights (`147,003` senses):** `noun` (`80,394`), `name` (`22,518`), `verb` (`19,252`), `character` (`10,180`), `adj` (`5,208`), `adv` (`2,498`), `affix` (`1,277`), `phrase` (`892`), `suffix` (`870`), `intj` (`800`), `syllable` (`791` senses across `787` headwords), `pron` (`449`), `particle` (`375`).
- **Inflection metadata & tag health (`624,069` rows):**
  - `0` `table-tags` or `inflection-template` rows, `2,488` `error-unrecognized-form` rows, `16` bare `form` rows (several with merged inline furigana like `言いった -> 言う`, `来きた -> 来る`), `3` `error-unknown-tag` rows, `9,074` `canonical` rows (including katakana-to-hiragana script folds like `ちゃっ -> チャッ`), `35,467` `alternative` rows, and `12,680` `hiragana,historical` rows (the primary source of false links like `しよ -> 緒`, `いう -> 酉`, `まし -> 猿`, `せい -> 勢`, `ば -> 赤の広場`).
- **IPA coverage DB-wide:** `63,036 / 91,957` (`68.55%`) entries carry clean kana readings in `entries.ipa` (`0` non-kana garbage strings); `3,851` kanji-containing entries lack `ipa`.
- **Full-DB encoding scan:**
  - `senses.gloss:wiki_markup`: `4` rows (`#193 どこ` x2 with `[[[noun]]]`/`[[[collective noun]]]`, plus `絶する` and `掛絡` with `[[...`).
  - `entries.etymology:control_or_invisible`: `13` rows (invisible `U+2060` Word Joiner around `/⁠...⁠/` in `ドナー`, `旅路`, etc.); `entries.etymology:wiki_markup`: `7` rows (`犬に論語`, `一昨日来い`, `高嶺の花`, `我が立つ杣`, etc.); `entries.etymology:pua_or_idc`: `4` rows (valid IDC glyph decomposition in `対`, `畑`, `竃`, `虜`).
  - `senses.gloss:control_or_invisible`: `3` rows (`U+2060` in `狭`, `雨雫`; `U+00AD` soft hyphen in `ぞえ`); `senses.gloss:pua_or_idc`: `2` rows (`𪮇`, `𪮷` valid IDC composition).
- **Full-DB junk scan (none in top-500 sample):**
  - `entries.punct_or_digit_only`: `246` entries (`⠁`, `〇`, `○`, `&`, `©`, `№`, `×`, etc.).
  - `entries.non_target_script`: `737` entries (ASCII/loanwords like `c++`, `r&b`, `k.k.`, CJK Extension B rare kanji, and proverbs with `、`).
  - `senses.stub_lt2`: `32` rows (single-character kanji glosses like `こん: "献"`, `そ: "粗"`, `麿: "I"`).
  - `senses.boilerplate`: `24` rows (mix of valid `"see through"`/`"see you later"` phrases and internal `See ...` cross-references like `〇: See ○`, `守: see mamori above`, `百姓: See under Etymology 1`).

---

## Actionable Recommendations

1. **Demote or filter `pos = 'syllable'` entries in `scripts/build-dictionary.ts` (eliminates 44 of 96 defects):**
   - Either add `'syllable'` to `ja`'s `skipPos` (like `ko`) or strictly demote `syllable` senses behind all lexical/grammatical POS (`particle`, `verb`, `suffix`, `conj`, `intj`, `prefix`, `counter`, `noun`, `pron`, `adv`) so gojūon descriptions never hijack `の`, `に`, `て`, `は`, `が`, `た`, `を`, `で`, `し`, `と`, `な`, `も`, `だ`, `か`, `ん`, etc., and add missing honorific prefix senses onto `お` and `ご`.
2. **Populate `entries.rank` from `scripts/coverage-corpus-ja.txt` and rank Japanese senses & readings (eliminates remaining Category 1 & Category 2 defects):**
   - Rank modern Japanese grammatical/lexical senses and readings ahead of Classical Chinese etymons (`気`, `機`, `屋`, `君`, `奴`, `先生`), rare/homograph readings (`本`, `出来`, `所`, `代`, `彼`, `枚`, `事`, `次`), archaic/narrow homographs (`ない`, `まし`, `もの`, `など`, `たち`, `おり`, `とき`, `くらい`, `たく`, `いく`, `大丈夫`, `見え`, `はず`, `漫画`, `ほう`, `なし`, `やり`, `せい`, `すべて`), and weekday clippings (`日`).
   - Align `entries.ipa` with `S0` on multi-reading kanji so `口` (`くち`), `回` (`かい`), `度` (`たび`/`ど`), `際` (`さい`), `本` (`ほん`), `枚` (`まい`), `事` (`こと`), `次` (`つぎ`), `所` (`ところ`), `出来` (`でき`), `代` (`だい`), `彼` (`かれ`) never pair mismatched readings with `S0` glosses, and backfill missing `ipa` on `奴` (`やつ`).
   - Unwrap dangling colon parent headers (`#193 どこ`, `#411 大阪`).
3. **Clean `ja` `inflections`, `form-of` targets, and kana aliases (eliminates all 15 Category 3 defects & 8 kana coverage misses):**
   - Exclude or demote `hiragana,historical` rows (`12,680` rows) and cross-script katakana `canonical` rows (`ちゃっ -> チャッ`) below modern verb/inflection rows (`しよ -> 緒`, `いう -> 酉`, `まし -> 猿`, `せい -> 勢`).
   - Prefer active/modern stem/imperfective lemmas (`くれる`, `付ける`, `掛ける`) over archaic/rare hypothetical homographs (`来る`, `吐く`, `書く`), fix `でしょ -> だす`, and emit kana `alternative` links for high-frequency kanji-only words (`内 -> うち`, `全て -> すべて`, `所 -> ところ`, `未だ -> まだ`, `何 -> なん`, `後 -> あと`, `駄目 -> ダメ`, `更に -> さらに`, `沢山 -> たくさん`, `勿論 -> もちろん`).
   - Strip leading `〜` in `ちゃう` (`〜てしまう -> てしまう`) and handle multi-word auxiliary contractions (`ている`, `ておき`, `でいる`) in `parseFormOfGloss()`.
4. **Strip leftover wiki markup and invisible format characters:**
   - Clean the `4` `[[[`/`[[` wiki-markup glosses (`#193 どこ`, `絶する`, `掛絡`), `7` etymology `[[[` strings, `16` `U+2060`/`U+00AD` control chars, and merged-ruby `form` inflections (`言いった -> 言う`).
