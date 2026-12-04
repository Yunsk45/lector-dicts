# Modern Standard Arabic (`ar`) Dictionary Quality Audit

- **Language:** Modern Standard Arabic (`ar`)
- **Release tag:** `dict-ar-2026-11-24b`
- **SHA-256:** `37211421186c5d53e416e5a7367abedd2e2dd5513cfd215fdb9af07b211805c7`
- **File size:** `83.80 MB`
- **Source:** Wiktionary (English edition), extracted by `wiktextract` and published by `kaikki.org` (`kaikki.org-dictionary-Arabic.jsonl`, dump date `2026-10-30`, CC BY-SA 4.0), extended with curated entries (`scripts/curated-entries/ar.json`)
- **Database scale:** `26,521` entries · `60,714` senses · `375,509` inflections · `3,017` related forms · `28,739` `lemma_variants` rows (`1,995` multi-variant entries; `1,848` zero-sense variant rows) · `0` ranked entries
- **Sample evaluated:** `500` most frequent distinct resolved entries from `scripts/coverage-corpus-ar.txt` (`389` `EXACT` + `110` `INFL` + `1` `LOOSE`; cutoff rank `R652`, skipping `32` unresolved raw tokens and `120` deduplicated repeats)

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **87 / 500** | Distinct sampled entries with >=1 defect (`#124`, `#150`, `#154`, `#173`, `#212`, `#224`, `#231`, `#240`, `#389`, `#405`, `#440` each span `2` categories) |
| **Defect rate** | **17.40%** (`17.4%`) | 95% Wilson CI: **[14.33%, 20.97%]** (`z = 1.96`, `n = 500`) |
| 1. `wrong_or_missing_first_sense` | **78 / 500** (`15.60%`) | Proclitic/suffix/imperfect hijacks (`17`), archaic/rare/variant homographs (`26`), misaligned/circular masdar & participle pointers (`19`), proper/letter-name hijacks (`8`), Wiktionary stubs/factual errors/wrong `ipa` (`8`) |
| 2. `wrong_pos` | **8 / 500** (`1.60%`) | `character` (`#124 ل`), `name` hijacking common definite nouns/adj or proclitic (`#150`, `#173`, `#212`, `#224`, `#231`, `#389`, `#405`) |
| 3. `broken_lemma_or_inflection_link` | **11 / 500** (`2.20%`) | `9` wrong winning `INFL` lemmas on unranked `rowid` (`التي->الة`, `يكون->كون`, `يجب->جب`, `يقول->قول`, `تقول->قول`, `الدول->دول`, `المعلومات->معلوم`, `الحكم->حكمة`, `السكان->سكان`) + `2` bogus unpointed matches (`بانه->بانة`, `كله->كلة`) |
| 4. `junk_entry` | **1 / 500** (`0.20%`) | `#154 الخاصة` (sole sense is `"See خَاصَّة (ḵāṣṣa)"` boilerplate stub) |
| 5. `encoding_problem` | **0 / 500** (`0.00%`) | `0` real corruptions (`14` `entries.etymology` + `2` `lemma_variants.etymology` `U+2060` hits are benign paired `/⁠...⁠/` Lua slash wrappers; `0` `U+202C`/`U+FFFD`/mojibake/markup in top 500) |
| **Top-500 raw token coverage** | **93.6%** (`468 / 500`) | `329` exact + `137` via `inflections` + `2` via `arabicLooseKey` (`32` unresolved: `31` proclitic/enclitic/definite forms + `1` brand loanword `تويتر`) |

---

## Methodology & Sampling Notes

- **Sampling:** Inspected all `500` entries (`#001` `في` at `R1` through `#500` `اصحاب` at `R652`) of `/tmp/lector-dict-audit/bundles/ar-top500.txt`, built from `scripts/coverage-corpus-ar.txt` (`4,822` Arabic-script tokens, folded via `foldArabicKey` in `ReaderApp/languages/text.ts`).
- **Direct SQLite & schema verification:** Inspected every entry `#001`–`#500` in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-ar.db` (`entries`, `senses`, `lemma_variants`, `inflections`, `related_forms`, `meta`), examining all `senses` (`sort_order`), all `lemma_variants` (`rank`, `source_word`, `ipa`, `etymology`), all outgoing `inflections` rows (`rowid`, `lemma`, `source_form`, `source_lemma`, `type`), and `form-of` target resolution.
- **Automated flag & calibration decisions (`FLAGS` treated as hints only):**
  - **`SELF_LOOP_INFL` (`18` automated hits, `0` defects):** All `18` top-500 self-loops occur because unvocalized/hamza-folded headwords merge multiple vocalized forms (`source_form !== source_lemma`, e.g., `أن <-> آن`, `أمر <-> آمر`, `بدا <-> بدأ`, `كما <-> كمأ`). None has `source_form === source_lemma` (`0` in top 500).
  - **`PROPER_NOUN_S0` (`14` auto-flags <= R300; `7` flagged overall):** Core top-500 proper names (`#021 الله`, `#043 محمد`, `#091 السعودية`, `#108 مصر`, `#144 الارض` *Earth*, `#188 اليمن`, `#202 العراق`, `#208 ايران`, `#235 سوريا`, `#296 الكويت`, `#317`–`#499` countries/months/scriptures, `#451 الامم` *United Nations*) are valid top-500 names and are **not** flagged. Only the `7` entries where a city/region/surname/title hijacks an everyday Arabic word or proclitic (`#150 المدينة`, `#173 الملك`, `#212 وان`, `#224 الكتاب`, `#231 الجديدة`, `#389 المصري`, `#405 الشرق`) are flagged under Categories 1 and 2.
  - **`LETTER_OR_CHAR_S0` (`3` auto-flags; `2` flagged):** `#124 ل` (`[character]` ahead of `[prep]` `لِـ`) and `#238 الف` (`[noun]` letter name ahead of `[num]` `thousand`) are flagged under Category 1 (`#124 ل` also under Category 2 `wrong_pos`). `#205 م` (`R248`, `[character]` ahead of `[symbol]` `p.m.` / `AD, CE` / `meter`) lacks any closed-class lexical homograph and represents a corpus abbreviation/letter token, so it is **not** flagged (consistent with `es` `c`/`d`/`s`/`m`).
  - **`verbal noun of X` / `active participle of X` (`19` flagged, `9` excluded):** Arabic Wiktionary systematically places unglossed `"verbal noun of <verb> (form N)"` headers at `S0` ahead of concrete translations (compensated partially at runtime only for `nominal`-tagged inflections by `VERBAL_NOUN_POINTER` and `ARABIC_PARTICIPLE_POINTER` in `ReaderApp/shared/sense-order.ts`). To stay calibrated and avoid over-counting transparent verbal nouns, we excluded `9` entries whose `S0` pointer resolves directly to a verb with the matching primary action meaning (`#100 حياة -> حيي`, `#179 اتحاد -> اتحد`, `#217 استخدام -> استخدم`, `#264 بناء -> بنى`, `#346 زيادة -> زاد`, `#364 دفاع -> دافع`, `#382 قوة -> قوي`, `#448 نسبة -> نسب`, `#488 تنظيم -> نظم`). We flagged the `19` entries where `S0` is circular (`#094 وقت`, `#467 بحر`), points to an unrelated/misaligned or Form-I-collided verb (`#140 دين`, `#156 حكومة`, `#164 وجود`, `#174 ولاية`, `#191 جيش`, `#298 واقع`, `#328 تعليم`, `#330 علاقة`, `#377 مباراة`, `#423 وصول`, `#432 تطبيق`, `#446 قرار`), or buries a concrete/adverbial/prepositional primary meaning behind multiple pointers or literal senses (`#245 خارج`, `#288 كتاب`, `#304 ادارة`, `#339 مباشرة`, `#460 حساب`).
  - **Valid living polysemy & `form-of` exclusions:** Curated entries (`#046 لك`, `#049 لي`, `#114 امر`, `#166 شركة`, `#213 اثناء`, `#233 رجل`, `#241 شرطة`, `#256 اصبح`, `#271 تعمل`, `#278 حصول`, `#294 امن`, `#331 الي`, `#349 معظم`, `#412 مني`) succeed at `S0` (though `#193 تقول` retains a broken `INFL` tie-break). Valid living homographs/polysemy (`#004 ان`, `#039 علي`, `#060 وفي`, `#082 بان`, `#090 العربية`, `#092 عمل`, `#093 اخر`, `#116 عبر`, `#117 فقد`, `#132 لما`, `#160 احمد`, `#176 عدة`, `#185 عدم`, `#196 صور`, `#216 ضمن`, `#222 ثانية`, `#227 عمر`, `#229 ابي`, `#247 نحو`, `#258 قانون`, `#259 حد`, `#260 حق`, `#263 مجتمع`, `#265 حسن`, `#266 صحيح`, `#273 ذكر`, `#285 باسم`, `#297 مراة`, `#312 كلمة`, `#336 عرض`, `#341 اسرائيل`, `#344 تعلم`, `#356 ودى` [`INFL(دي)`], `#361 اشهر`, `#368 قسم`, `#374 تعرف`, `#375 سبب`, `#387 وفق`, `#392 ترى`, `#393 جون`, `#401 نشر`, `#408 حكم`, `#425 اعتبر`, `#428 بحث`, `#434 طلب`, `#441 عزيز`, `#445 سوى`, `#449 احب`, `#461 شمال`, `#466 اعلم`, `#472 وطن`, `#475 دعم`, `#487 تحمل`) are **not** counted as defects.
  - **Strict `wrong_pos` rule:** Only non-lexical/proper-name POS tags (`character`, `name`) on top-500 common words are counted in Category 2 (`8` entries). Valid lexical homographs (`verb` vs `noun` vs `adj` vs `adv` vs `article`) and `#238 الف` (`S0.pos = 'noun'`) are not double-counted.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 78 / 500)

Seventy-eight sampled entries fail at `S0` (or vocalize `S0` with an unrelated proper-noun IPA) across five systemic Wiktionary/folding patterns:

#### A. Unvocalized proclitic, prepositional-suffix, and imperfect homograph hijacks (`17`)

Because `EXACT` headword lookup runs before proclitic stripping (`و-`/`ف-`/`ب-`) and `inflections` in both `extract.ts` and `ReaderApp`, rare/minor standalone lemmas matching common attached/inflected strings intercept high-frequency tokens:

| #Index | Rank | Word | Actual DB `S0` | Expected Primary Sense (`S0`) |
| --- | ---: | --- | --- | --- |
| `#070` | R77 | `وقد` | `[verb]` `to ignite, to burn` (sole sense; `وَقَدَ`) | `وَقَدْ` (`and indeed, and already` = `وَ + قَدْ`) |
| `#081` | R92 | `لها` | `[verb]` `to divert oneself, to fool around, to putz around` (`لَهَا`) | `[prep]` `to her, for her, it has` (`لِـ + هَا`) |
| `#083` | R94 | `تكون` | `[verb]` `to be established, to be created, to be formed...` (`تَكَوَّنَ`) | `تَكُونُ` (`she/it is, will be` — imperfect of `كَانَ`) |
| `#089` | R100 | `وهي` | `[verb]` `alternative form of وَهَى (wahā)` (sole sense) | `وَهِيَ` (`and she, and it` = `وَ + هِيَ`) |
| `#099` | R111 | `فان` | `[adj]` `evanescent, transitory, transient, ephemeral` (`فَانٍ`) | `فَإِنَّ / فَإِنْ` (`for indeed, so if` = `فَـ + إِنَّ/إِنْ`) |
| `#103` | R116 | `يتم` | `[verb]` `to be or become an orphan` (`يَتِمَ`) | `يَتِمُّ` (`is completed, takes place` — imperfect of `تَمَّ`) |
| `#128` | R146 | `لهم` | `[adj]` `greedy, covetous, voracious, gluttonous` (`لَهِم`) | `[prep]` `to them, for them, they have` (`لِـ + هُمْ`) |
| `#184` | R223 | `داخل` | `[verb]` `to befall, to seize, to come over` (`S0–S3` `دَاخَلَ`; `S5–S7` inside) | `[prep]/[noun]` `inside, within, interior` (`دَاخِل`) |
| `#212` | R256 | `وان` | `[name]` `Van (the capital city of Van Province, Turkey)` | `وَأَنَّ / وَإِنَّ / وَإِنْ` (`and that / and if`) |
| `#219` | R265 | `لكم` | `[verb]` `to punch, to box` (sole sense; `لَكَمَ`) | `[prep]` `to you (pl.), for you (pl.), you have` (`لِـ + كُمْ`) |
| `#308` | R384 | `بلا` | `[verb]` `to test, to try` (`بَلَا`; `S1:[prep] without`) | `[prep]` `without` (`بِلَا`) |
| `#318` | R400 | `الحق` | `[verb]` `to cause (someone) to reach...` (`أَلْحَقَ`) | `[noun]` `the truth, the right` (`اَلْحَقّ`) |
| `#333` | R420 | `انك` | `[noun]` `lead, Pb` (`آنُك`; `r=0 أنك` has `0` senses) | `[conj]` `that you, indeed you` (`أَنَّكَ / إِنَّكَ`) |
| `#347` | R439 | `فلا` | `[verb]` `to withdraw from sucking` (`S1: to wean`) | `فَلَا` (`so not, then no` = `فَـ + لَا`) |
| `#350` | R443 | `وهم` | `[verb]` `to conjecture, to guess, to presume, to ween...` (`وَهَمَ`) | `وَهُمْ` (`and they`) / `[noun]` `وَهْم` (`illusion`, `S4–S5`) |
| `#439` | R559 | `اليك` | `[verb]` `get away!` (`S1: take`) | `[prep]` `to you` (`إِلَيْكَ / إِلَيْكِ`) |
| `#442` | R566 | `توجد` | `[verb]` `to be passionately in love` (`S1: to grieve`; `تَوَجَّدَ`) | `تُوجَدُ` (`is found, exists, there is` — passive of `وَجَدَ`) |

#### B. Archaic, rare, dialectal, slang, or wrong-variant homographs burying core lexical senses (`26`)

- `#110` `شخص` (`R124`): `S0–S12` rare verb `شَخَصَ` (`to rise, to tower up`) ahead of `S13:[noun] person, individual`.
- `#148` `نفس` (`R173`, `INFL(نفسه)`): `S0–S10` rare verbs `نَفُسَ/نَفِسَ` (`to be priceless, stingy, envy, in childbed`) ahead of `S11:[noun] self` / `S12: in idafa with an enclitic` / `S15: same` / `S18: spirit, soul`.
- `#153` `ام` (`R180`): `S0:[article] dialectal form of اَلْ (al-)` (`r=0 ام`) ahead of `r=1 أم` (`S1:[noun] mother`, `S4:[conj] or`).
- `#161` `حرب` (`R189`, `INFL(الحرب)`): `S0:[verb] to be enraged, to be furious, to be angry` (`حَرِبَ`, `ipa=حَرِبَ`) ahead of `S1:[noun] war`.
- `#220` `مركز` (`R266`): `S0:[noun] place where the flag is planted in the ground` ahead of `S1: center, midst` and `S2: base, headquarters`.
- `#240` `دول` (`R293`, `INFL(الدول)`): `S0:[verb] to internationalize` (`دَوَّلَ`, `ipa=دَوَّلَ`) ahead of `S1:[noun] plural of دَوْلَة` (`states, countries`).
- `#244` `حال` (`R297`): `S0–S6:[verb] to change, to be transformed` (`حَالَ`) ahead of `S7:[noun] condition, state, situation`.
- `#248` `بدا` (`R301`, `INFL(يبدو)`): `lemma_variants` `r=0` is `بدأ` (`S0:[verb] to begin`, `ipa=بَدَأَ`) ahead of `r=1 بدا` (`S1:[verb] to appear`, target of `يبدو`).
- `#257` `شعب` (`R316`, `INFL(الشعب)`): `S0–S11` archaic verb `شَعَبَ` (`to gather, unite; to mend; to disperse; to split`) ahead of `S13–S14:[noun] tribe, race; a people, nation`.
- `#283` `السنة` (`R353`): `lemma_variants` `r=0` is `ألسنة` (`S0:[noun] plural of لِسَان`, `ipa=أَلْسِنَة`) ahead of `r=1 السنة` (`S1:[name] the sunnah`; `السَّنَة` *the year* is only in `inflections`).
- `#289` `نوع` (`R359`): `S0:[verb] to diversify` (`نَوَّعَ`, `ipa=نَوَّعَ`) ahead of `S2:[noun] type, variety` and `S3: species`.
- `#295` `رغم` (`R365`, `INFL(الرغم)`): `S0–S6` Classical verb `رَغِمَ` (`to force, compel; humiliate; stick in the dirt`) ahead of `S8:[noun] forcefulness, dislike` (`despite` omitted).
- `#322` `دور` (`R405`): `S0–S1:[verb] to turn in a circle, to spin` (`دَوَّرَ`, `ipa=دَوَّرَ`) ahead of `S3:[noun] role` and `S4:[noun] turn`.
- `#324` `صغيرة` (`R409`): `S0:[noun] a minor sin` ahead of `S1:[adj] feminine singular of صَغِير` (`small, young`).
- `#359` `مشروع` (`R456`): `S0:[adj] kosher` ahead of `S5:[adj] lawful, legitimate` and `S6:[noun] scheme, project`.
- `#394` `حصل` (`R500`): `S0:[verb] to be educed, to be taken forth, to be extracted` ahead of `S1: to happen` and `S4: to obtain, get, acquire`.
- `#396` `طويلة` (`R502`): `S0:[noun] a long rope attached to animals to graze` ahead of `S1:[adj] feminine singular of طَوِيل` (`long, tall`).
- `#421` `قدم` (`R531`, `INFL(القدم)`): `S0–S18` literary verb `قَدَمَ` (`to precede`, `ipa=قَدَمَ`; also `S1` ends with stray `]`) ahead of `S19:[noun] foot`.
- `#431` `مال` (`R547`, `INFL(المال)`): `S0:[adv] obsolete spelling of مَا لِ (mā li)` (`ipa=مَالِ`) ahead of `S1:[noun] property, possessions` and `S4: money`.
- `#437` `نعم` (`R557`): `S0–S4:[verb] to live in comfort`, `S5:[noun] cattle, livestock` ahead of `S6:[adv] yes`.
- `#440` `سكان` (`R561`, `INFL(السكان)`): `S0:[noun] rudder, helm, steering wheel of a ship` (`S1: steering wheel of a car`, `S2: cutler`) ahead of `S3:[noun] plural of سَاكِن` (`inhabitants`).
- `#447` `مكتب` (`R572`): `S0:[noun] maktab, elementary school` ahead of `S1: desk` and `S2: office`.
- `#450` `اهم` (`R575`): `S0:[verb] to grieve, to distress, to worry` (`أَهَمَّ`, `ipa=أَهَمَّ`) ahead of `S3–S4:[adj] more important; most important`.
- `#455` `مدى` (`R586`): `S0:[verb] to stretch, extend` and `S1:[verb] To be able to (can) in Saudi Arabic...` ahead of `S5: duration, period` and `S6: extent, range, reach`.
- `#457` `وجه` (`R588`): `S0–S9` rare verb `وَجُهَ` (`to be a man of distinction, to be notable`, `ipa=وَجُهَ`) ahead of `S11:[noun] face`.
- `#493` `قطر` (`R644`): `S0–S6` verb `قَطَرَ` (`to drip, dribble, trickle; to form a train of camels`) ahead of `S12:[noun] region, country` and `S16:[name] Qatar`.

#### C. Misaligned, circular, or multi-header `"verbal noun of X"` / `"active participle of X"` pointers (`19`)

- **Circular self-loops (`2`):** `#094` `وقت` (`S0: verbal noun of وَقَتَ` -> self, burying `S1: time`) and `#467` `بحر` (`S0: verbal noun of بَحَرَ` -> self, burying `S1: sea`).
- **Misaligned/Form-I-collided/buried masdars (`15`):** `#140` `دين` (`دان` opens with *to owe money* ahead of `S1: religion`), `#156` `حكومة` (`حكم` *to exercise authority* ahead of `S1: government`), `#164` `وجود` (`S0–S1` two headers to `وجد` *to find* ahead of `S2: existence`), `#174` `ولاية` (`ولي` *to be close to* ahead of `S1: province`, `S2: state`), `#191` `جيش` (`جاش` *agitation, tumult* ahead of `S1: army`), `#288` `كتاب` (`S0–S1` two headers ahead of `S2: book`), `#304` `ادارة` (`S0–S4` header + *turning/reverting/startup* ahead of `S5: management, administration`), `#328` `تعليم` (`علّم` folded onto Form I `علم` *to know* ahead of `S1: teaching, education`), `#330` `علاقة` (`علق` *to hang on* ahead of `S1: relationship`), `#339` `مباشرة` (`باشر` *to carry out* ahead of `S1:[adv] directly`), `#377` `مباراة` (`بارى` *to disagree, contend* ahead of `S1: contest, match`), `#423` `وصول` (`وصل` *to unite, join* ahead of `S1: arrival`), `#432` `تطبيق` (`طبّق` folded onto `طبق` *plate* ahead of `S1: application`), `#446` `قرار` (`قر` *to be cold* ahead of `S1: decision`), `#460` `حساب` (`S0–S1` two headers ahead of `S2: account`, `S3: calculation`).
- **Bare participle pointers (`2`):** `#245` `خارج` (`S0: active participle of خَرَجَ` ahead of `S1:[noun] outside` and `S4:[prep] outside`) and `#298` `واقع` (`S0: active participle of وَقَعَ` [*to fall down*] ahead of `S1:[noun] reality`).

#### D. Letter-name & proper-noun hijacks, Wiktionary stubs, factual errors, and wrong `ipa` (`15` not yet listed above; `16` counting `#212 وان`)

- **Letter names (`2`):** `#124` `ل` (`S0:[character]` ahead of `S2:[prep] to, for`) and `#238` `الف` (`S0:[noun] Name of the first letter...` ahead of `S1:[num] thousand`).
- **Proper-noun hijacks (`6` + `#212 وان`):** `#150` `المدينة` (`Medina` ahead of `S2:[noun] the city`), `#173` `الملك` (`99 Names of Allah` only, omitting *the king*), `#224` `الكتاب` (`the Quran` / `Bible` only, omitting *the book*), `#231` `الجديدة` (`El Jadida, Morocco` only, omitting *the new [f.]*), `#389` `المصري` (`a surname` only, omitting *the Egyptian*), `#405` `الشرق` (`Oriental, Morocco` only, omitting *the East*).
- **Bare Wiktionary boilerplate/stubs (`4` + `#050 ولا`):** `#050` `ولا` (`For non-idiomatic uses, see...`), `#097` `اجل` (`only used in مِنْ أَجْلِ and لِأَجْلِ`), `#154` `الخاصة` (`See خَاصَّة`), `#225` `الماضي` (`inflection of مَاضٍ` -> `ماض` `[adj] sharp`), `#228` `كذلك` (`Used other than figuratively...: see...`).
- **Factually wrong person in `S0` (`2`):** `#111` `عليها` (`first-person singular feminine of عَلَى` instead of **`third-person`**) and `#122` `عليك` (`first-person singular masculine/feminine of عَلَى` instead of **`second-person`**).
- **Wildly wrong `entries.ipa` on primary sense (`1`):** `#320` `الموت` (`S0:[noun] death.` has `ipa=NULL` on `r=0 الموت`, causing `entries.ipa` and runtime lookup to display `r=1 آلموت`'s reading **`آلَمُوت`** *Alamut*). *(Similarly, `0`-sense `r=0` variants pollute `entries.ipa` on `#047 اكثر` `اُكْثُرْ`, `#067 احد` `اُحْدُ`, and `#126 اكبر` `اُكْبُرْ`, though `r=1` carries the right `ipa` in `lemma_variants`.)*

---

### 2. Wrong Part of Speech (`wrong_pos`: 8 / 500)

Zero entries have `NULL`, empty, or invalid POS tags, and zero have `S0.pos` directly contradicting `S0.gloss`. All `8` `wrong_pos` defects stem from `character` or `name` homographs taking `sort_order = 0` on top-500 common words:

| #Index | Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | ---: | --- | --- | --- |
| `#124` | R141 | `ل` | `character` — `The twenty-third letter of the Arabic alphabet...` | `prep` (`to, for`) |
| `#150` | R176 | `المدينة` | `name` — `Medina (a major city... Saudi Arabia)` | `noun` (`the city`) |
| `#173` | R208 | `الملك` | `name` — `God, the King/Sovereign/... (one of the 99 Names of Allah)` | `noun` (`the king` / `the dominion`) |
| `#212` | R256 | `وان` | `name` — `Van (the capital city of Van Province, Turkey)` | `conj` (`وَأَنَّ / وَإِنَّ / وَإِنْ`) |
| `#224` | R270 | `الكتاب` | `name` — `the Quran` | `noun` (`the book`) |
| `#231` | R278 | `الجديدة` | `name` — `El Jadida (a city in Casablanca-Settat, Morocco)` | `adj` (`the new [f.]`) |
| `#389` | R495 | `المصري` | `name` — `a surname` | `adj` / `noun` (`the Egyptian`) |
| `#405` | R512 | `الشرق` | `name` — `Oriental (a region of Morocco)` | `noun` (`the East`) |

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 11 / 500)

Zero `inflections` rows are orphaned, zero link to zero-sense entries, zero are same-source self-loops, and zero `S0` `form-of` strings fail target lookup in `entries`. However, **11 sampled entries** fail lemma resolution via `inflections` (`entries.rank` is `NULL` across the entire DB, so ties resolve solely by `i.rowid`):

| #Index | Rank | Surface / Entry | Actual Winning `inflections` Row (`rowid 1`) | Expected Lemma |
| --- | ---: | --- | --- | --- |
| `#012` | R12 | `التي` | `الة` (`construct,dual` of `آلة` = `instrument, utensil`) ahead of `الذي` | `الذي` (`who, that, which [f.]`) |
| `#066` | R73 | `يكون` (`كون`) | `rowid=38510 -> كون` (`Form II كَوَّنَ / verbal noun`) ahead of `rowid=38511` | `كان` (`to be`) |
| `#109` | R123 | `يجب` (`جب`) | `rowid=25689 -> جب` (`cistern, well / to sever`) ahead of `rowid=25692` | `وجب` (`to be necessary, must`) |
| `#118` | R134 | `يقول` (`قول`) | `rowid=18113 -> قول` (`Form II قَوَّلَ / verbal noun`) ahead of `rowid=18114` | `قال` (`to say`) |
| `#193` | R234 | `تقول` | `rowid 1 -> قول` (`Form II قَوَّلَ / verbal noun`) ahead of `قال` | `قال` (`to say`) |
| `#240` | R293 | `الدول` (`دول`) | `rowid=44004 -> دول` (`singular`, `[verb] to internationalize`) ahead of `rowid=44005` | `دولة` (`state, country`) |
| `#242` | R295 | `بانه` (`بانة`) | `rowid=356593 -> بانة` (`unpointed`, `singulative of بَان` *ben tree*) ahead of `356594 -> بان` | `بِـ + أَنَّ + هُ` (`that he/it`) |
| `#307` | R383 | `المعلومات` (`معلوم`) | `rowid=52955 -> معلوم` (`[adj] known`) ahead of `52956 -> معلومات` & `52957 -> معلومة` | `معلومة` / `معلومات` (`information`) |
| `#342` | R433 | `الحكم` (`حكمة`) | `rowid=8972 -> حكمة` (`broken-form,plural` *wisdoms*) ahead of `rowid=8973` | `حكم` (`rule, governance, judgment`) |
| `#440` | R561 | `السكان` (`سكان`) | `rowid=51301 -> سكان` (`singular`, `rudder, helm`) ahead of `rowid=51302` | `ساكن` (`inhabitant`) |
| `#494` | R645 | `كله` (`كلة`) | `rowid=360224 -> كلة` (`unpointed`, `bombshell, cannonball`) — sole row | `كل` (`all, every` + `-هُ`) |

*(Non-blocking note on base lemmas & `LOOSE`: Exact-matched base lemmas such as `#001 في -> فم`, `#002 من -> منى`, `#004 ان -> أن/آن`, `#041 له -> ل`, `#081 لها -> ل`, `#128 لهم -> ل`, `#219 لكم -> ل`, and `#493 قطر -> قطار` carry spurious or alternate `inflections` rows masked by `EXACT` lookup, and `#356 دي -> ودى` reflects an Egyptian demonstrative token falling onto a Classical `وَدَى` imperative cell on Form II `وَدَّى`.)*

---

### 4. Junk Entries (`junk_entry`: 1 / 500)

| #Index | Rank | Word | Actual | Expected |
| --- | ---: | --- | --- | --- |
| `#154` | R181 | `الخاصة` | Sole sense is `[noun] See خَاصَّة (ḵāṣṣa)` — a bare boilerplate cross-reference stub completely lacking a definition | `[adj] the special, private, specific` (or full substantive gloss) |

All other `499` sampled entries are genuine Arabic lexemes, inflections, or proper names with substantive glosses, and `500 / 500` (`100.0%`) carry non-NULL `entries.ipa`.

---

### 5. Encoding Problems (`encoding_problem`: 0 / 500)

`0 issues found` in the 500 sampled entries. All `500` sampled `entries.word` keys are valid NFC UTF-8, and zero sampled rows across `entries.word`, `entries.ipa`, `senses`, `inflections`, and `related_forms` contain `U+FFFD`, mojibake, HTML tags/entities, raw `{{...}}`/`[[...]]` wiki markup, or stray bidi override characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`). *(A single stray closing bracket `]` appears in `#421 قدم` `S1: "to return (from a journey)]"`.)*

- **Verified benign `U+2060` (`WORD JOINER`) hits (`14` in `entries.etymology` + `2` in `lemma_variants.etymology`):** Direct codepoint inspection confirms every occurrence across `#015 او`, `#023 بين`, `#048 عام`, `#065 عالم`, `#077 ليس`, `#108 مصر`, `#109 جب`, `#131 سنة`, `#140 دين`, `#202 العراق`, `#251 برنامج`, `#270 تاريخ`, `#290 وزير`, `#452 الصين` (and `lemma_variants` `#029 كما -> كمأ`, `#333 انك -> آنك`) consists strictly of **paired `U+2060` characters wrapping slash transliterations `/\u2060...\u2060/`** (e.g., `/⁠ʾō⁠/`, `/⁠bēn⁠/`, `/⁠Miṣrāma⁠/`, `/⁠ērag⁠/`, `/⁠barnāmag⁠/`) emitted intentionally by Wiktionary's Lua formatting to prevent line breaks next to `/`. No `U+202C` or broken encoding occurs anywhere in the 500 sampled entries.

---

## Top-500 Raw Frequency Coverage & Unresolved Tokens

- **Corpus source:** `scripts/coverage-corpus-ar.txt` (`4,822` Arabic-script tokens from `wordfreq-ar`, folded via `foldArabicKey`).
- **Raw top-500 direct-DB coverage:** **93.6%** (`468 / 500`: `329` `EXACT` + `137` `INFL` + `2` `LOOSE` fallback hits; **`32` unresolved**).
  - The `2` `LOOSE` fallback hits are `R44 فى -> في` (undotted *yāʾ* spelling of `في`, valid) and `R158 وعلى -> وعلي -> وعل` (a false hit on `وَ + عَلَى` because `extract.ts` skips `ReaderApp`'s `arabicConjunctionStage`).
- **Breakdown of the `32` unresolved raw top-500 tokens:**
  - **Proclitic / enclitic & definite `الـ` forms (`31`, `96.9%` of misses):**
    - `29` proclitic/enclitic forms carrying `وَ-/فَ-/بِ-/لِ-/سَ-` or `-كَ`: `R39 وهو`, `R66 ومن`, `R82 بشكل`, `R130 والتي`, `R157 وذلك`, `R166 وكان`, `R174 وما`, `R185 ولم`, `R201 وهذا`, `R213 لكل`, `R217 بالنسبة`, `R226 والذي`, `R245 بكل`, `R275 وسلم`, `R281 بالاضافة`, `R283 وانا`, `R288 وبعد`, `R322 لمدة`, `R334 وليس`, `R396 وانت`, `R398 ومع`, `R403 بهذه`, `R408 سيكون`, `R411 وكانت`, `R421 بذلك`, `R422 بهذا`, `R444 يمكنك`, `R471 وكذلك`, `R492 وقال`.
    - `2` definite `الـ` forms missing from `inflections`: `R346 البعض` (`بعض` in `entries`) and `R369 المزيد` (`مزيد` in `entries`). All `31` resolve dynamically via `ReaderApp`'s `arabicStemsStage`.
  - **Genuine missing entry (`1`, `3.1%` of misses):** `R475 تويتر` (*Twitter* — a web-corpus brand proper noun rather than a core Arabic vocabulary gap).

---

## Full-DB Structural & Encoding Health

Across all `26,521` entries, `60,714` senses, `375,509` inflections, `3,017` related forms, and `28,739` `lemma_variants` rows in `dictionary-ar.db`:

| Check | Count | Notes |
| --- | ---: | --- |
| `entries` with `rank IS NOT NULL` | `0` | Unranked DB (`ORDER BY i.rowid` on tie-breaks) |
| Zero-sense entries / empty gloss / `NULL` POS | `0` / `0` / `0` | Clean relational integrity |
| Orphaned / zero-sense-target / `table-tags` inflections | `0` / `0` / `0` | Clean link targets DB-wide |
| `self_loop_inflections` (`inflected_form = lemma`) | `1,224` | `1,189` valid cross-variant foldings (`source_form != source_lemma`); `35` same-source (`0` in top 500) |
| `error-unrecognized-form` / `form` / `canonical` / `alternative` / `unpointed` | `785` / `3` / `23,711` / `2,038` / `21,907` | `0` `error-unknown-tag` rows; `unpointed` drives `#242 بانه` and `#494 كله` collisions |
| `entries` missing `ipa` (`NULL` or empty) | `209` (`0.79%`) | `99.21%` DB-wide vocalization coverage (`100.0%` in top 500) |
| `lemma_variants` zero-sense rows (`rank = 0` stubs) | `1,848` (`127` at `rank = 0`) | Zero-sense `rank = 0` imperatives pollute `entries.ipa` (`اكثر`, `احد`, `اكبر`, `اله`, `اصل`) |
| `entries.etymology:control_or_invisible` | `371` | `370` `U+2060` (`/⁠...⁠/`) + `3` `U+202C` (`ميم`, `يتيم`, `جرو` around Phoenician script) |
| `senses.gloss` / `entries.word` / `inflections.form` encoding hits (outside top 500) | `1`+`1` / `1` / `3` | `متكبر` (`U+202B`/`U+202C`), `اثخن` (stray `]]`), `فيتامين c` (`mixed_script`), `قرض:ap:`/`ال+f`/`+fا -> مجدول` |
| `entries.non_target_script` / `punct_or_digit_only` / `senses.boilerplate` | `128` / `9` / `5` | Judeo-Arabic Hebrew-script entries (`מלך`, `אל`, `אהל`) + `پ`; `،`, `؛`, `؟`, `٢٩`; `مغربي`, `الخاصة`, `اراك لاحقا`, `مستهان` |

---

## Actionable Recommendations

1. **Populate `entries.rank` and protect high-frequency proclitics & inflections in `scripts/build-dictionary.ts`:**
   - Rank entries from `scripts/coverage-corpus-ar.txt` so `selectInflectionLemma` prefers `الذي` over `الة` (`#012`), `كان` over `كون` (`#066`), `وجب` over `جب` (`#109`), `قال` over `قول` (`#118`, `#193`), `دولة` over `دول` (`#240`), `معلومة` over `معلوم` (`#307`), `حكم` over `حكمة` (`#342`), and `ساكن` over `سكان` (`#440`).
   - Stop `unpointed` alias generation (`21,907` rows) from mapping attached pronoun forms onto unrelated `-ة` nouns (`#242 بانه -> بانة`, `#494 كله -> كلة`).
   - Extend `scripts/curated-entries/ar.json` for unpatched proclitic/enclitic/imperfect homographs (`وقد`, `لها`, `تكون`, `وهي`, `فان`, `يتم`, `لهم`, `وان`, `لكم`, `الحق`, `انك`, `فلا`, `وهم`, `اليك`, `توجد`), plus fix `#154 الخاصة` (`See خَاصَّة`) and `#225 الماضي` (`inflection of مَاضٍ`).
2. **Prune zero-sense `lemma_variants` stubs and order `lemma_variants` & `senses` at build time:**
   - Drop the `1,848` zero-sense `lemma_variants` rows (including the `127` `rank = 0` imperative/jussive stubs that leak `اُكْثُرْ`, `اُحْدُ`, `اُكْبُرْ` into `entries.ipa`), and ensure `entries.ipa` aligns with the winning `S0` variant (`#320 الموت` `اَلْمَوْت` instead of `آلَمُوت`, `#248 بدا`, `#283 السنة`, `#153 ام`).
   - Demote `character` (`#124 ل`), `name` hijacks (`#150 المدينة`, `#173 الملك`, `#224 الكتاب`, `#231 الجديدة`, `#389 المصري`, `#405 الشرق`), Wiktionary usage/meta-headers (`#050 ولا`, `#097 اجل`, `#228 كذلك`), archaic/Form II–IV verb homographs (`شخص`, `نفس`, `حرب`, `حال`, `شعب`, `نوع`, `رغم`, `دور`, `قدم`, `نعم`, `وجه`, `قطر`, `مكتب`, `مركز`, `مشروع`, `حصل`, `اهم`, `مدى`, `بلا`, `مال`, `صغيرة`, `طويلة`), and unglossed `"verbal noun of X"` / `"active participle of X"` pointers (`وقت`, `بحر`, `كتاب`, `ادارة`, `جيش`, `حكومة`, `وجود`, `ولاية`, `دين`, `تعليم`, `علاقة`, `مباشرة`, `مباراة`, `وصول`, `تطبيق`, `قرار`, `حساب`, `خارج`, `واقع`) below their primary modern senses.
3. **Fix Wiktionary template bugs & clean minor DB artifacts:**
   - Correct the reversed grammatical person labels on `#111 عليها` (`first-person` -> `third-person`) and `#122 عليك` (`first-person` -> `second-person`).
   - Strip stray `]` / `]]` (`#421 قدم` `S1`, `اثخن`), strip invisible `\p{Cf}` controls (`U+2060` across `370` etymologies, `U+202C`/`U+202B` in `ميم`, `يتيم`, `جرو`, `متكبر`), filter malformed `inflections` keys (`قرض:ap:`, `ال+f`, `+fا`), and separate Judeo-Arabic Hebrew-script records (`128` entries) from the Arabic-script index.
