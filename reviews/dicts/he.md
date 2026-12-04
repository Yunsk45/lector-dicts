# Modern Hebrew (`he`) Dictionary Quality Audit

- **Language:** Modern Hebrew (`he`)
- **Release tag:** `dict-he-2026-11-24`
- **SHA-256:** `5962c3499fd25112a023bc5e76dba53dced34f671c507f1332cfbeb8385567a3`
- **File size:** `23.57 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Hebrew.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0), extended with `scripts/he-roots-curated.json` and `scripts/he-lead-forms.json`
- **Database scale:** `14,379` entries · `23,929` senses · `120,810` inflections · `3,830` related forms · `92,108` `he_readings` rows (`21,060` ambiguous) · `7,719` `he_root_words` rows (`1,897` roots) · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-he.txt` (`471` `EXACT` + `29` `INFL`; cutoff rank `R624`, skipping `63` unresolved raw tokens and `61` deduplicated repeats)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **51 / 500** | Distinct sampled entries with >=1 defect (`#043` spans 3 categories; `#171`, `#299`, `#348` span 2) |
| **Defect rate** | **10.20%** (`10.2%`) | 95% Wilson CI: **[7.84%, 13.16%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **37 / 500** (`7.40%`) | Proclitic/unpointed consonant homograph hijacks (`21`), archaic/rare S0 (`11`), Wiktionary stubs (`2`), misrouted `form-of` (`2`), wildly wrong primary `ipa` pointing (`#416 פני`) |
| 2. `wrong_pos` | **4 / 500** (`0.80%`) | `suffix` (`#043 ־שהו`), contradictory `adj` (`#090 כאן`), `name` (`#299 עלי`, `#348 המקום`) |
| 3. `broken_lemma_or_inflection_link` | **15 / 500** (`3.00%`) | `11` wrong winning `INFL` lemmas (`שהוא -> ־שהו`, `שיש -> שש`, `הכל -> הכיל`, etc.) + `4` broken `form-of` target strings (`#083 שני`, `#171 אחרים`, `#179 הבית`, `#216 שתי`) |
| 4. `junk_entry` | **0 / 500** (`0.00%`) | Zero non-word, foreign-script, or boilerplate-only junk entries in top-500 sample |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | `0` real corruptions (`7` `entries.etymology` `U+2060` hits are benign `/⁠...⁠/` Lua non-breaking slash wrappers) |
| **Top-500 raw token coverage** | **87.4%** (`437 / 500`) | `382` exact + `55` via `inflections` (`0` fallback, `63` unresolved: `59` proclitic forms + `4` lexical gaps) |

---

## Methodology & Sampling Notes

- **Sampling:** Inspected all `500` lines (`#001` `את` at `R1` through `#500` `שנות` at `R624`) of `/tmp/lector-dict-audit/bundles/he-top500.txt`, extracted from `scripts/coverage-corpus-he.txt` (`4,962` Hebrew-script tokens from `wordfreq-he`, folded via `foldHebrewKey`).
- **Direct SQLite & runtime cross-verification:** Inspected every entry `#001`–`#500` in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-he.db` (`entries`, `senses`, `inflections`, `related_forms`, `he_readings`, `he_root_words`), and verified `form-of` target parsing directly against `ReaderApp/api/src/lib/lookup/entry.ts` (`parseFormOfGloss`, `findLemmaEntry`).
- **Automated flag & calibration decisions (`FLAGS` treated as hints only):**
  - **`LETTER_OR_CHAR_S0` (`11` hits excluded):** `#023 ב`, `#040 ה`, `#093 ל`, `#096 ו`, `#115 מ`, `#136 כ`, `#146 א`, `#290 ש`, `#455 ג`, `#458 י`, and `#463 ת` are `wordfreq` punctuation/hyphen split artifacts (from Hebrew numerals/abbreviations like `א'`, `ב'`, `ג'`, `ה'`, `י'`, `ת'` and hyphenated prefixes like `ב-2020`, `ל-10`). Unlike Russian (`в`, `и`, `с`) or Spanish (`y`, `a`), Hebrew single-letter prepositions/conjunctions/article are proclitics keyed under maqaf entries (`ב־`, `ה־`, `ל־`, `ו־`, `מ־`, `כ־`, `ש־`, all cleanly populated in `entries`). None of the `11` bare letters hijacks a standalone lexical word and none is counted as defective.
  - **`PROPER_NOUN_S0` (`3` flagged) & `ABBREV_S0` (`1` flagged):** `#028 ישראל` (`Israel`), `#206 הארץ` (`Israel (the country)` — genuine idiomatic Modern Israeli usage alongside `S1: the land`), `#222 ירושלים` (`Jerusalem`), and `#443 ד"ר` (`Dr.`) — plus `#272 משה`, `#349 יהודה`, `#350 יצחק`, `#372 יוסף`, `#373 יעקב`, `#439 שלמה`, `#464 אלוהים`, and `#472 אברהם` — are valid top-500 names/titles and are **not** flagged. By contrast, `#299 עלי` (`Eli` vs `עָלַי` `"on me"`) and `#348 המקום` (`God` vs `"the place"`) ARE proper-noun hijacks of core Modern Hebrew words and are flagged under Categories 1 and 2.
  - **`FORM_OF_MISSING_TARGET` (`4` hits confirmed):** Testing `parseFormOfGloss` + `foldWord` from `ReaderApp/api/src/lib/lookup/entry.ts` against `dictionary-he.db` confirms all `4` fail target lookup at runtime (`findLemmaEntry` returns `undefined`): `#083 שני` & `#216 שתי` retain unsplit `שניים \ שְׁנַיִם` (`"שניים \\ שנים"`), and `#171 אחרים` & `#179 הבית` retain trailing gender marker `m` (`"אחר m"`, `"בית m"`), with no inline English gloss at `S0`.
  - **Strict `wrong_pos` rule:** Only `#043 ־שהו` (`suffix`), `#090 כאן` (`adj` directly contradicting `"Here, at this place."`), `#299 עלי` (`name`), and `#348 המקום` (`name`) are counted in `wrong_pos`. Valid lexical-category homographs (`noun` vs `verb` vs `adj` vs `adv`) and valid `אפילו` (`prep` `"even"`) / `למשל` (`prep_phrase`) are not double-counted.
  - **Valid living polysemy & `form-of` entries excluded:** `#014 היה` (`"to be:"` gives the real primary gloss despite trailing `:`), `#037 שם` (`name` vs `there`), `#038 אותו` & `#081 אותה` (`the same` vs `him/her`), `#066 אף` (`nose` vs `even/also`), `#184 העיר` (`woke/remarked` vs `the city`), `#186 טובה` (`favor` vs `good [f.]`), `#242 צריכה` (`consumption` vs `needs [f.]`), `#265 שכל` (`intelligence` vs `ש־ + כל`), `#269 כנסת` (`assembly` vs `The Knesset`), `#270 כסף` (`silver` vs `money`), `#280 קשר` (`to tie/link` vs `connection`), `#293 הבא` (`the arriving` vs `next`), `#311 משנה` (`deputy` vs `matters/changes`), `#323 שר` (`sing` vs `minister`), `#324 אוכל` (`food` vs `eating`), `#375 מדבר` (`desert` vs `speaking`), `#376 עולה` (`immigrant` vs `rising/costing`), `#379 שכן` (`dwell` vs `neighbor`), `#399 רע` (`evil/something bad` vs `bad`), `#471 פרק` (`unload` vs `chapter/episode`), and `#489 עצמה` (`power` vs `herself`) represent living common Modern Hebrew homographs/polysemy and are excluded from defects (though noted for frequency-based sense ordering).

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 37 / 500)

Thirty-seven sampled entries fail at `sort_order = 0` (or carry wildly wrong `entries.ipa` on the primary sense) across five systemic causes:

1. **Unpointed proclitic/contraction words hijacked by rare or defective homographs (12):**
   - `#043` `־שהו` (`INFL(שהוא)`): suffix stub `Some-, any-` captures rank-44 `שהוא` (`שֶׁהוּא` `"that he / which is"`).
   - `#049` `ולא`: sole sense `[conj] or else` (`וָלֹא`) misses dominant `וְלֹא` (`"and not, nor"`).
   - `#121` `שהם`: sole sense `defective spelling of שוהם` (`"onyx"`) misses `שֶׁהֵם` (`"that they"`).
   - `#191` `בזה`: `[verb] ... of בָּז` (`"scorns, despises"`) misses `בְּזֶה` (`"in this, by this"`).
   - `#225` `בשם`: sole sense `defective spelling of בושם` (`"perfume"`) misses `בְּשֵׁם` (`"in the name of"`).
   - `#233` `מכל`: sole sense `container, bin` (defective `מיכל`) misses `מִכָּל` (`"from all, of all"`).
   - `#235` `שבו`: sole sense `agate` (Biblical gemstone) misses `שֶׁבּוֹ` (`"in which"`), `שָׁבוּ` (`"returned"`), and `שְׁבוּ` (`"sit!"`).
   - `#248` `שאת`: Biblical infinitive of `נשא` / `tumor` misses `שֶׁאַתְּ` (`"that you [f.]"`) and `שֶׁאֶת` (`"that [obj.]"`).
   - `#279` `לשם`: sole sense `A kind of stone` (Biblical gemstone) misses `לְשֵׁם` (`"for the sake of"`) and `לְשָׁם` (`"to there"`).
   - `#355` `בעיר`: `flammable` / `domestic grazing beasts` misses `בָּעִיר` (`"in the city"`).
   - `#378` `שיהיה`: sarcastic slang `yeah right, whatever; oh, please` (+ `Used other than...`) lacks compositional `"that [it] will be; may it be"`.
   - `#425` `שבה`: Biblical `to capture` precedes `שָׁבָה` (`"she returned"`) and misses `שֶׁבָּהּ` (`"in which [f.]"`).
2. **Archaic, Biblical, or rare lexical homograph hijacks (`20`), including identical-pointing collisions that bypassed `he-lead-forms.json` (`הן`, `עליו`):**
   - `#019` `כי` (`[adv] so, thus` ahead of `S1:[conj] because`), `#042` `טוב` (`[noun] goodness, fairness` [*tuv*] with `ipa=טוֹב` [*tov*] ahead of `S1:[adj] good`), `#147` `הן` (`lo! behold` ahead of `S3:[pron] they (feminine)`), `#150` `עליו` (`its leaves` ahead of `S1:[prep] on him/it`), `#177` `עבודה` (`worship, service` ahead of `S1: work, job, labor`), `#193` `רואה` (`prophet, seer` ahead of `S2:[verb] seeing`), `#211` `דקות` (`fem. pl. of דק "thin"` ahead of `S1: minutes`), `#244` `הנה` (`alternative form of הֵן: they (f.)` ahead of `S2: here is`), `#245` `חושב` (`to be calculated` [*khushav*] ahead of `S1: thinking` [*khoshev*]), `#262` `לתת` (`malt` [*letet*] ahead of `S1: to give` [*latet*]), `#284` `בר` (`grain` ahead of Modern senses), `#299` `עלי` (`[name] Eli` ahead of `S3: on me`), `#312` `רבה` (`to increase, multiply`, completely omitting `S0:[adj] fem. of רב "much, great"` from `senses`), `#325` `הרי` (`mountains of` ahead of `S1: indeed / after all`), `#338` `אלי` (`my god` ahead of `S3: to me`), `#348` `המקום` (`[name] God` ahead of `S1: the place`), `#370` `שונות` (`[noun] variance, diversity` [*shonut*], omitting `adj` fem. pl. `"different, various"` from `senses`), `#403` `חברי` (`[adj] friendly`, omitting `construct/possessed` `"members of / my friends"` from `senses`), `#422` `מפני` (`Against: preventing or repelling`, omitting `"because of, due to"`), `#479` `הללו` (`imperative of הילל "praise!"` ahead of `S1–S2: these, those`).
3. **Bare Wiktionary boilerplate/meta-headers (`2`):**
   - `#060` `אשר` (`Introduces a subordinate clause.` ahead of `S1–S3: who, which, that`) and `#178` `כזה` (`Used other than figuratively or idiomatically: see כ־, זה.` ahead of `S1: such`).
4. **Misrouted `pos='noun'` on plural `form-of` entries (`2`):**
   - `#171` `אחרים` (`[noun] plural indefinite form of אחר m`) and `#441` `אחרות` (`[noun] indefinite feminine plural form of אחר`) route runtime lookup to `אחר`'s `S2:[noun] hind part` instead of `S0:[adj] other, further` (`#171` also fails `findLemmaEntry` due to `m`).
5. **Wildly wrong `entries.ipa` vocalized pointing for primary sense (`1`):**
   - `#416` `פני`: `S0:[noun] plural construct state form of פָּנִים (paním)` (*pnei* `פְּנֵי־`, `"face/surface of"`) is valid, but `entries.ipa` stores **`פֶּנִי`** (*peni* = `"penny"` from `S4`, echoed in `he_readings.pointed = פֶּנִי`).

| #Index | Rank | Word | Actual DB (`S0` / `ipa`) | Expected Primary (`S0` / `ipa`) |
| --- | ---: | --- | --- | --- |
| `#019` | R19 | `כי` | `[adv] so, thus` | `[conj] because, for, since` |
| `#042` | R43 | `טוב` | `[noun] goodness, fairness` (`ipa=טוֹב`) | `[adj] good, fair, fine` |
| `#043` | R44 | `־שהו` | `INFL(שהוא) -> ־שהו [suffix] Some-, any-` | `ש־ + הוא` (`that he / which is`) |
| `#049` | R50 | `ולא` | `[conj] or else` (`ipa=וָלֹא`) | `[conj] and not, nor` (`וְלֹא`) |
| `#060` | R63 | `אשר` | `[conj] Introduces a subordinate clause.` | `[conj] who, which, that` |
| `#121` | R128 | `שהם` | `[noun] defective spelling of שוהם` (`onyx`) | `שֶׁהֵם` (`that they, who are`) |
| `#147` | R159 | `הן` | `[particle] lo! as expressing surprise...` | `[pron] they (feminine)` |
| `#150` | R162 | `עליו` | `[noun] plural form of עָלֶה ...: its leaves` | `[prep] Form of על + 3ms ('on him/it')` |
| `#171` | R195 | `אחרים` | `[noun] plural indefinite form of אחר m` | `[adj] plural indefinite form of אחר` |
| `#177` | R203 | `עבודה` | `[noun] worship, service` | `[noun] work, job, labor` |
| `#178` | R204 | `כזה` | `[adv] Used other than figuratively...: see כ־, זה.` | `[adv] such, like this` |
| `#191` | R220 | `בזה` | `[verb] Fem. sg. present/past of בָּז` (`scorns`) | `בְּזֶה` (`in this, by this`) |
| `#193` | R222 | `רואה` | `[noun] prophet, seer` | `[verb] present tense of ראה ('seeing')` |
| `#211` | R242 | `דקות` | `[adj] fem. pl. indefinite form of דַּק` (`thin`) | `[noun] plural indefinite of דקה ('minutes')` |
| `#225` | R259 | `בשם` | `[noun] defective spelling of בושם` (`perfume`) | `בְּשֵׁם` (`in the name of`) |
| `#233` | R270 | `מכל` | `[noun] container, bin` (`mekhal`) | `מִכָּל` (`from all, of all`) |
| `#235` | R272 | `שבו` | `[noun] agate` | `שֶׁבּוֹ` (`in which`) / `שָׁבוּ` (`returned`) |
| `#244` | R284 | `הנה` | `[pron] alternative form of הֵן: they (f.)` | `הִנֵּה` (`here is, here's, look`) |
| `#245` | R286 | `חושב` | `[verb] to be calculated` (`ipa=חֻשַּׁב`) | `[verb] present of חשב ('thinking')` (`חוֹשֵׁב`) |
| `#248` | R290 | `שאת` | `[verb] bare infinitive of נָשָׂא` (`S1: tumor`) | `שֶׁאַתְּ` (`that you [f.]`) / `שֶׁאֶת` (`that [obj.]`) |
| `#262` | R307 | `לתת` | `[noun] malt` (`ipa=לֶתֶת`) | `[verb] to-infinitive of נתן ('to give')` (`לָתֵת`) |
| `#279` | R328 | `לשם` | `[noun] A kind of stone` (`leshem`) | `לְשֵׁם` (`for the sake of`) / `לְשָׁם` (`to there`) |
| `#284` | R333 | `בר` | `[noun] grain` | Modern Hebrew (`wild`, `bar`, `clean`, `-able`) |
| `#299` | R356 | `עלי` | `[name] a male given name, Eli` (`ipa=עֵלִי`) | `[prep] Form of על + 1sg ('on me')` (`עָלַי`) |
| `#312` | R371 | `רבה` | `[verb] to increase, to multiply` | `[adj] fem. sg. of רב ('much, great')` |
| `#325` | R389 | `הרי` | `[noun] plural construct state form of הַר` | `[particle]/[intj] after all, indeed` (`הֲרֵי`) |
| `#338` | R403 | `אלי` | `[noun] 1sg possessed form of אֵל` (`my god`) | `[prep] Form of אל + 1sg ('to me')` (`אֵלַי`) |
| `#348` | R419 | `המקום` | `[name] God` | `[noun] singular definite of מקום ('the place')` |
| `#355` | R427 | `בעיר` | `[adj] flammable` (`S1: domestic grazing beasts`) | `בָּעִיר` (`in the city, in a city`) |
| `#370` | R446 | `שונות` | `[noun] variance, diversity` (`ipa=שׁוֹנוּת`) | `[adj] fem. pl. of שונה ('different')` (`שׁוֹנוֹת`) |
| `#378` | R459 | `שיהיה` | `[intj] yeah right, whatever; oh, please` | `שֶׁיִּהְיֶה` (`that [it] will be; may it be`) |
| `#403` | R501 | `חברי` | `[adj] friendly` | `חַבְרֵי־` (`members of`) / `חֲבֵרַי` (`my friends`) |
| `#416` | R515 | `פני` | `S0` valid, but `ipa=פֶּנִי` (`penny`) | `ipa=פְּנֵי־` (`pnei`, matching `S0`) |
| `#422` | R524 | `מפני` | `[prep] Against: preventing or repelling...` | `[prep] because of, due to; from before` |
| `#425` | R529 | `שבה` | `[verb] to capture (took captive).` | `שֶׁבָּהּ` (`in which [f.]`) / `שָׁבָה` (`returned`) |
| `#441` | R546 | `אחרות` | `[noun] indefinite feminine plural form of אחר` | `[adj] indefinite feminine plural of אחר` |
| `#479` | R595 | `הללו` | `[verb] Masc. pl. imperative of הילל` (`ipa=הַלְּלוּ`) | `[det]/[pron] these, those` (`הַלָּלוּ`) |

*(Note: Upstream `S0` hijacks also affect lemma previews on valid inflections `#192 עצמו -> עצם [noun: bone]`, `#285 הולך` & `#296 ללכת -> הלך [noun: traveler]`, `#386 העם -> עם [prep: With]`, `#408 לעבוד -> עבד [noun: slave]`, and `#435 לקחת -> לקח [noun: lesson, moral]` — mitigated at runtime where `buildEntry` filters by `pos` — while `ReaderApp` compensates for many of the S0 hijacks above via `LEAD_SENSES.he` in `languages/lead-senses.ts`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 4 / 500)

Four sampled entries carry an invalid, directly contradictory, or non-lexical/proper-name `S0.pos` on a common Modern Hebrew word (`0` `NULL`/empty POS tags exist anywhere in the DB):

| #Index | Rank | Word | Actual (`S0.pos` & Gloss) | Expected `S0.pos` |
| --- | ---: | --- | --- | --- |
| `#043` | R44 | `־שהו` | `suffix` (`INFL(שהוא)`: `Some-, any-`) | `conj` + `pron` (`ש־ + הוא`) |
| `#090` | R93 | `כאן` | `adj` (`Here, at this place.` — contradicts locative adverb) | `adv` (`S1`) |
| `#299` | R356 | `עלי` | `name` (`a male given name, Eli`) | `prep` (`עָלַי`, `"on me"`) |
| `#348` | R419 | `המקום` | `name` (`God`) | `noun` (`הַמָּקוֹם`, `"the place"`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 15 / 500)

Zero `inflections` rows are orphaned, zero point to zero-sense entries, and zero self-loop. However, **15 sampled entries** fail lemma resolution due to **11 wrong winning `inflections` rows** (`entries.rank` is `NULL`, and defective spellings / verbal nouns / rare imperatives capture high-frequency proclitic or inflected tokens) and **4 dangling `form-of` targets**:

1. **Wrong winning `inflections` lemmas (`11`):**
   - `#043` `R44` `שהוא` → `־שהו` (`rowid=47925`, `alternative`, `[suffix] Some-, any-`) instead of `ש־ + הוא`.
   - `#087` `R90` `שיש` → `שש` (`rowid=10618`, `imperative` for `שִׂישׂ`, `[num] six`) instead of `ש־ + יש`.
   - `#104` `R109` `הכל` → `הכיל` (`rowid=28965`, `imperative,masculine,singular` for `הָכֵל`, `[verb] To contain`) instead of `ה־ + כל`.
   - `#159` `R175` `ביום` → `ביים` (`rowid=100982`, `noun-from-verb` for `בִּיּוּם`, `[verb] to stage, to produce`) instead of `ב־ + יום`.
   - `#169` `R193` `שהיה` → `שהה` (`rowid=81867`, `noun-from-verb` for `שְׁהִיָּה`, `[verb] to stay`) instead of `ש־ + היה`.
   - `#196` `R225` `הגדול` → `גידול` (`rowid=103928`, `definite,singular` for `הַגִּדּוּל`, `[noun] growth / tumor`) instead of `ה־ + גדול`.
   - `#226` `R261` `האדם` → `האדים` (`rowid=91505`, `imperative,masculine,singular` for `הַאֲדֵם`, `[verb] to redden`) instead of `ה־ + אדם`.
   - `#231` `R268` `לבית` → `ביית` (`rowid=70144`, `error-unrecognized-form` for `לְבַיֵּת`, `[verb] to domesticate`) instead of `ל־ + בית`.
   - `#409` `R507` `מאשר` → `מאושר` (`rowid=33017`, `canonical`, `[adj] Happy, content`, beating `rowid=33018` `אושר` & `rowid=33019` `אישר` and missing `"than"`).
   - `#450` `R556` `ממני` → `מימן` (`rowid=9985`, `feminine,imperative,singular` of `"to fund"` under `[noun] hydrogen`, beating `rowid=9986` `מן` & `rowid=9987` `מ־`).
   - `#476` `R591` `בתור` → `בתר` (`rowid=19596`, `participle,passive` for `בָּתוּר`, `[noun] piece of cut meat`) instead of `בתור` / `ב־ + תור`.
2. **Broken `form-of` targets failing `findLemmaEntry` (`4`):**
   - `#083` `R86` `שני`: `masculine construct state of שניים \ שְׁנַיִם` → `targetFold="שניים \\ שנים"` (`not in DB`, no inline gloss).
   - `#171` `R195` `אחרים`: `plural indefinite form of אחר m (akhér)` → `targetFold="אחר m"` (`not in DB`, no inline gloss).
   - `#179` `R205` `הבית`: `singular definite form of בַּיִת m (báyit).` → `targetFold="בית m"` (`not in DB`, no inline gloss).
   - `#216` `R249` `שתי`: `feminine construct state of שניים \ שְׁנַיִם` → `targetFold="שניים \\ שנים"` (`not in DB`, no inline gloss).

*(Collapsed raw-token note: Between `R1` and `R624`, four additional `INFL`-resolved corpus tokens collapsed onto already-sampled lemmas also resolve to wrong lemmas in `dictionary-he.db`: `R265 שונים -> שנה` ["year" instead of `שונה` "different"], `R283 החברה -> חבר` ["male friend" instead of `חברה` "company/society"], `R327 לבין -> בן` ["son" instead of `בין` "between"], and `R383 חברת -> חבר`. Additionally, `EXACT` entries carry masked noisy incoming `inflections` rows such as `#009 עם -> את`, `#013 אם -> אב`, `#016 אבל -> נבל`, `#060 אשר -> נשר`, `#151 רבים` vs `#325 הרי`, `#171 אחרים -> החרים`, `#318 הגיד -> גיד`, `#370 שונות -> שנה`, `#389 מתי -> מתים`.)*

---

### 4. Junk Entries (`junk_entry`: 0 / 500)

`0 issues found` in the 500 sampled entries. Every sampled entry is a legitimate Hebrew word, inflected form, proper name, or `wordfreq` single-letter artifact with English glosses. Sample IPA coverage is **`96.0%` (`480 / 500`)**: only `20` sampled entries lack `ipa` (`10` single-letter characters `#023 ב`, `#040 ה`, `#093 ל`, `#096 ו`, `#115 מ`, `#136 כ`, `#146 א`, `#455 ג`, `#458 י`, `#463 ת` plus `10` words/abbreviations `#034 לך`, `#074 ידי`, `#126 בני`, `#143 עושה`, `#281 שעות`, `#289 ע"י`, `#435 לקחת`, `#443 ד"ר`, `#454 אמרה`, `#474 איתך`). Note `#324 אוכל` carries standard Hebrew meteg `U+05BD` (`אֹֽכֶל`).

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are clean NFC UTF-8, and zero sampled rows in `entries.word`, `entries.ipa`, `senses`, `inflections`, `related_forms`, `he_readings`, or `he_root_words` contain `U+FFFD`, mojibake, HTML entities/tags, raw wiki markup, `U+034F` CGJ, or stray bidi overrides.

- **Verified benign `entries.etymology` `U+2060` (`WORD JOINER`) hits (`7`):** Direct codepoint inspection of `entries.etymology` on `#002 של`, `#026 בין`, `#078 אדם`, `#102 שנה`, `#199 שלום`, `#302 תחת`, and `#349 יהודה` confirms that every hit consists solely of paired `U+2060` (`WORD JOINER`) characters wrapping phonemic slash transcriptions (`/\u2060sillī\u2060/`, `/\u2060bēn\u2060/`, `/\u2060adamu\u2060/`, `/\u2060šanatu\u2060/`, `/\u2060šalōm\u2060/`, `/\u2060taḥta\u2060/`, `/\u2060Yaudi\u2060/`) emitted intentionally by Wiktionary's `Module:IPA` / `Module:script utilities` to prevent line breaks adjacent to `/`. No bidi overrides (`U+202A`–`U+202E`) or corrupted characters appear anywhere in the 500 sampled entries.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-he.txt` (`4,962` tokens from `wordfreq-he`, folded via `foldHebrewKey`).
- **Raw top-500 direct-DB coverage:** **`87.4%`** (`437 / 500`: `382` `EXACT` + `55` `INFL` + `0` fallback; **`63` unresolved**).
- **Breakdown of the `63` unresolved raw top-500 tokens:**
  - **59 proclitic-prefixed forms (`93.7%` of misses):** Unsegmented words carrying Hebrew proclitics (`ש־`, `ב־`, `ל־`, `ו־`, `ה־`, `מ־`, `כ־`, `וה־`, `ול־` — `שלא`, `בכל`, `שאני`, `בבית`, `לכל`, `שהיא`, `שזה`, `ואני`, `וגם`, `שאתה`, `בישראל`, `הזאת`, `והוא`, `הרב`, `באופן`, `המדינה`, `ואת`, `בדרך`, `בעולם`, `האלה`, `וזה`, `ואז`, `ועוד`, `שאין`, `בארץ`, `השני`, `ועל`, `הראשונה`, `בשנת`, `לזה`, `לכך`, `ואם`, `וכל`, `ולכן`, `האחרון`, `והיא`, `ויש`, `ומה`, `בירושלים`, `ואף`, `האמת`, `בכך`, `מצד`, `והם`, `באותו`, `בחיים`, `בעת`, `לישראל`, `בתחום`, `ואין`, `ככל`, `בראש`, `היהודי`, `שהיו`, `באתר`, `בידי`, `במסגרת`, `בצורה`, `החדשה`). All `59` have existing stems in `dictionary-he.db` and resolve at runtime via `ReaderApp`'s `hebrewProcliticsStage` (`api/src/lib/lookup/lang/he/proclitics.ts`).
  - **4 genuinely missing or non-compositional lexical items (`6.3%` of misses):** `R322 באמצעות` (`"by means of"`, stem `אמצעות` absent from DB), `R406 כגון` (`"such as"`, peeling `כ־` gives `גון -> גוון` `"hue"`), `R411 מנת` (`"portion of"` / `על מנת` `"in order to"`, `מנה` in DB has only verb `"to count"`), and `R472 בעקבות` (`"following, as a result of"`, peeling `ב־` gives `עקבות -> עקב` `"heel"`).

---

## Full-DB Structural & Encoding Health

Across all `14,379` entries, `23,929` senses, `120,810` inflections, `3,830` related forms, `92,108` `he_readings` rows, and `7,719` `he_root_words` rows in `dictionary-he.db`:

| Check | Count | Notes |
| --- | --- | --- |
| `entries` with `rank IS NOT NULL` | `0` | Unranked DB (`ORDER BY i.rowid` tie-breaks) |
| Zero-sense entries / empty gloss / NULL POS | `0` / `0` / `0` | Clean schema integrity |
| Orphaned / zero-sense-target / `self_loop` / `table-tags` inflections | `0` / `0` / `0` / `0` | Clean relational integrity |
| `error-unrecognized-form` / `form` / `canonical` / `alternative` inflections | `2,449` / `15` / `2,401` / `577` | `he-stats.json` totals `2,460` `error-*` + `form` rows |
| `entries` missing IPA (`NULL` or empty) | `942` (`6.55%`) | Strong `93.45%` DB-wide vocalization coverage (`96.0%` in sample) |
| `entries.etymology:control_or_invisible` | `99` | `97` benign `U+2060` (`/⁠...⁠/`) + `2` bidi markers (`יתום` `U+202C`, `לעז` `U+202E/U+202C`) |
| `senses.gloss:wiki_markup` | `3` | `הוגוורטס` (`{{w|J`), `פן` (`[[[in order that|in order]]]`), `קלמנטינה` (`{{taxlink|...`) |
| `inflections.form:control_or_invisible` & `U+034F` | `8` + `3` | `8` bidi marks (`U+202E`/`U+202C`/`U+2069`: `ישפה`, `ושתי`, `נבוכדנאצר`, `קונצנזוס`, `הרשאה`, `מג'נטה`, `פטדה`, `תרשיש`) + `3` `U+034F` CGJ (`ירושל͏ם`, `ויס͏טריה`, `ויס͏טריות`) |
| `entries.punct_or_digit_only` / `entries.non_target_script` | `27` / `22` | Punctuation/cantillation symbols (`@`, `"`, `-`, `...`, `׃`, `׆`) & `'period'`, Phoenician (`𐤉𐤓𐤅𐤔𐤋𐤉𐤌`), `הדקה ה־90` |
| `inflections.form:mixed_script` | `19` | Romanizations/abbrev variants (`li`/`la` -> `ל־`, `or` -> `מדופלם`, `gershayim` -> `"`) |
| `senses.boilerplate` / `senses.stub_lt2` | `17` / `0` | `14` `"Used other than figuratively..."` + `שדר: See שד״ר`, `ע"ש`, `התראה` |

---

## Actionable Recommendations

1. **Populate `entries.rank` and block proclitic hijacks in `scripts/build-dictionary.ts`:**
   - Rank entries using `scripts/coverage-corpus-he.txt` and protect high-frequency proclitic combinations (`שהוא`, `שיש`, `הכל`, `ביום`, `שהיה`, `הגדול`, `האדם`, `לבית`, `מאשר`, `ממני`, `בתור`, `ולא`, `שהם`, `בזה`, `בשם`, `מכל`, `שבו`, `שאת`, `לשם`, `בעיר`, `שיהיה`, `שבה`) so rare defective verbs/nouns (`־שהו`, `שש`, `הכיל`, `ביים`, `שהה`, `גידול`, `האדים`, `ביית`, `מאושר`, `מימן`, `בתר`, `שוהם`, `לֶתֶת`, `שְׁבוֹ`, `לֶשֶׁם`, `בָּעִיר`) do not override them.
   - Extend `scripts/he-lead-forms.json` (or add POS/gloss rules alongside pointing) to disambiguate identical-pointing collisions (`הן` `pron` before `particle`; `עליו` `prep` before `noun`; `טוב` `adj` before `noun`; `פני` `ipa=פְּנֵי־` before `פֶּנִי`) and fix `רבה`, `שונות`, `חברי`, `עבודה`, `רואה`, `דקות`, `הנה`, `חושב`, `לתת`, `בר`, `עלי`, `הרי`, `אלי`, `המקום`, `מפני`, `הללו`, `כי`, `אשר`, `כזה`, `כאן` (`adv`), `אחרים`/`אחרות` (`adj`).
2. **Fix `form-of` target cleaning and `parseFormOfGloss`:**
   - Strip trailing gender markers (` m`, ` f`, ` n`) and split backslash-separated unpointed/pointed pairs (`שניים \ שְׁנַיִם`) either during dictionary build or in `ReaderApp/api/src/lib/lookup/entry.ts` so `#083 שני`, `#171 אחרים`, `#179 הבית`, and `#216 שתי` resolve cleanly.
3. **Add the 4 missing non-compositional top-500 lexical items & clean DB artifacts:**
   - Add entries/senses for `באמצעות` (`"by means of"`), `כגון` (`"such as"`), `בעקבות` (`"following, as a result of"`), and `מנת` (`"portion/quota of"`; add noun senses to `מנה`).
   - Strip the `3` raw wiki-markup glosses (`הוגוורטס`, `פן`, `קלמנטינה`), strip `U+202C`/`U+202E`/`U+2069`/`U+034F` bidi/CGJ artifacts in `inflections` (`11` rows) and `etymology` (`2` rows), optionally strip `U+2060` (`97` rows), and filter the `27` punctuation-only / `19` Latin-romanization `inflections` rows (`or -> מדופלם`, `gershayim -> "`).
