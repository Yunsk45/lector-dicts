# Dictionary Quality Audit — Biblical Hebrew (`hbo`)

- **Release tag**: `dict-hbo-2026-11-24`
- **SHA-256**: `11eba8dc32f1c4cc4deb8a604711c2804eff2dd8be48fa142d42693edf66675a`
- **DB size**: `8.38 MB` (`6,248` entries, `9,761` senses, `45,026` inflections, `3,042` related forms, plus `4,811` `he_root_words` and `39,525` `he_readings` rows)
- **Source**: Open Scriptures Hebrew Bible (`openscriptures/morphhb` WLC XMLs) + Strong's Hebrew Dictionary / OSHB `HebrewLexicon` (`HebrewStrong.xml`, `LexicalIndex.xml`, `AugIndex.xml`; `CC BY 4.0` + Public Domain; built by `scripts/build-hbo-dictionary.ts`, not `kaikki`)
- **Schema & extra tables**: `lector_meta` (`attribution`, `sources`), `he_root_words` (`4,811` rows across `1,761` roots and `3,842` keys), `he_readings` (`39,525` unpointed→pointed tallies); `hasLemmaVariants=false`, `hasSourceWord=false`, `hasMarked=false`, `sensesRanked=false`
- **Audit sample**: 500 distinct entries sampled directly by `entries.rank` (`1`–`500` of `6,223` WLC-ranked entries; cutoff rank `500`, fallback source used: `false`), cross-checked against top-500 surface tokens from `ReaderApp/languages/hbo/content/starter/wordlist.json`

---

## Summary Scorecard

| Metric | Value | Notes |
| --- | --- | --- |
| **Unique defective entries** | **42 / 500** | Top-500 distinct WLC-ranked entry sample |
| **Defect rate** | **8.4%** | 95% Wilson CI: **[6.3%, 11.2%]** |
| `wrong_or_missing_first_sense` | 41 | Proper-noun hijacks (10), foreign inflected-form hijacks (8), Aramaic hijack (1), minor lexical homograph inversions (22) |
| `wrong_pos` | 10 | `S0.pos = 'name'` proper-noun hijacks on common lexical words (`#107`, `#202`, `#225`, `#304`, `#306`, `#398`, `#411`, `#433`, `#453`, `#467`) |
| `broken_lemma_or_inflection_link` | 0 | 0 orphans, 0 zero-sense targets, 0 self-loops, 0 broken `form-of` targets |
| `junk_entry` | 0 | All 500 sampled entries are legitimate WLC/Strong's lemmas or proclitics |
| `encoding_problem` | 1 | `#077 ירושל͏ם` (`U+034F` Combining Grapheme Joiner in `entries.word`, `entries.ipa`, and 15 `inflections.lemma` rows) |
| **Top-500 lemma & surface coverage** | **100.0% (500 / 500)** | `500 / 500` exact on `entries.rank`; `500 / 500` (`345` exact + `155` `inflections`) on `wordlist.json` surface tokens |

---

## Methodology & Sampling Notes

1. **Full bundle & DB verification**: Every entry `#001`–`#500` in `hbo-top500.txt` was inspected line-by-line alongside all `senses` (`1,414` top-500 rows), `entries.ipa`, `entries.etymology`, `inflections`, `related_forms`, `he_root_words`, `he_readings`, and `lector_meta` in read-only mode against `/tmp/lector-dict-audit/dbs/dictionary-hbo.db`, cross-referencing `scripts/lib/hbo-dictionary.ts` and `languages/hbo/content/starter/wordlist.json`.
2. **Calibration against automated flags**:
   - `PROPER_NOUN_S0` (`23` flags `≤ R300`): `20` are genuine dominant biblical proper names in WLC (`#002 יהוה`, `#019 ישראל`, `#038 דוד`, `#060 יהודה`, `#066 משה`, `#077 ירושל͏ם`, `#079 מצרים`, `#113 שאול`, `#151 יעקב`, `#152 אהרון`, `#168 שלמה`, `#182 בבל`, `#227 יהושוע`, `#236 יוסף`, `#265 ירדן`, `#269 מואב`, `#270 אפרים`, `#275 אברהם`, `#284 בנימין`, plus `#267 בעל` which is a ~79x vs ~84x near-tie with `master/husband`). Only `3` (`#107 נכה`, `#202 אסף`, `#225 כון`) were confirmed as hijacks `≤ R300`, along with `7` additional proper-noun hijacks at `R304`–`R467` (`#304 חנה`, `#306 צר`, `#398 גבעה`, `#411 אחז`, `#433 נבל`, `#453 נבט`, `#467 חנן`).
   - `LETTER_OR_CHAR_S0` (`#101 אלף`): **False positive** triggered by Strong's parenthetical etymology (`"the ox's head being the first letter of the alphabet..."`) inside the valid noun gloss `"a thousand"`.
   - `JUNK_NON_TARGET_SCRIPT` (`#077 ירושל͏ם`): Confirmed as `encoding_problem` (`U+034F` Combining Grapheme Joiner from WLC perpetuum ketiv/qere XML), not `junk_entry` (`Jerusalem` is a core R77 biblical name).
   - **Close homograph/polysemy calibration**: Near-ties where both senses are major high-frequency biblical words (`#027 שם` `שָׁם` "there" ~828x vs `שֵׁם` "name" ~864x; `#098 קרב` `קֶרֶב` "midst" ~227x vs `קָרַב` "approach" ~280x; `#137 די` Aramaic `דִּי` ~183x vs Hebrew `דַּי` ~39x; `#170 חטאה` "offence" vs "sin/sin-offering"; `#195 חיה` `חַי/חַיָּה` vs `חָיָה`; `#208 חלל`; `#219 נגע`; `#228 יתר`; `#247 מעל`; `#253 קבר`; `#254 שני`; `#267 בעל`; `#282 רעה`; `#310 שכם`; `#312 קנה`; `#336 גדל`; `#374 רחם`; `#377 סתר`; `#408 נצח`; `#434 חרם`; `#448 עשו`; `#455 שכר`; `#457 פעל`; `#472 לבן`; `#484 אמרי`; `#488 נכר`; `#495 אבל`) were **not** counted as defects.
   - **Strict `wrong_pos` rule**: Only `S0.pos = 'name'` hijacks on common top-500 words (`10` entries) were counted in `wrong_pos`; Strong's traditional substantive-origin `noun` tags on adverbial/prepositional fossil nouns whose `S0.gloss` begins with the noun etymology (`#104 תחת`, `#155 סביב`, `#403 בלתי`, `#431 תמיד`) and valid non-`name` lexical homographs were not counted under `wrong_pos`.

---

## Findings by Category

### 1. Wrong or Missing First Sense (`wrong_or_missing_first_sense`: 41)

All `41` `S0` defects trace back to a single algorithmic bug in `scripts/lib/hbo-dictionary.ts` (`buildHboLexicon`, lines 337–375):
- `entries.ipa` uses `top = own[0]`, sorted by **total WLC lemma frequency** (`lemma.count`, summing across all prefixed, suffixed, and conjugated tokens).
- However, `senses` (`contributions`) are sorted by **`ownWeight(lemma)`**, which counts only **bare unprefixed exact consonantal occurrences** (`surfaceLemmas.get(key)`), and also lets `foreign` inflected/prefixed forms (`key !== lemma.key`) compete when they appear bare `>= 2` times and account for `>= 10%` of bare surface occurrences!
- Consequently, verbs that rarely appear in bare uninflected Qal 3ms (because they occur in Hiphil, Niphal, wayyiqtol `וַיִּ־`, or with prefixes/suffixes) systematically lose `S0` to minor homographs, hapax proper names, Aramaic forms, or suffixed/prefixed tokens of completely different lemmas:

1. **Proper-noun hijacks on common lexical words (10)**: `#107 נכה` (3-occurrence `פַּרְעֹה נְכֹה` beats ~500x verb `נָכָה` AND overwrites `entries.ipa` to `נְכֹה`), `#202 אסף` (`Asaph` ~48x beats ~200x `אָסַף` "gather"), `#225 כון` (1x hapax `Kun` beats ~219x `כּוּן` "establish"), `#304 חנה` (`Hannah` ~13x beats ~143x `חָנָה` "encamp"), `#306 צר` (`Tyre` ~42x beats ~100+x `צַר` "adversary/distress"), `#398 גבעה` (`Gibeah` ~48x beats ~73x `גִּבְעָה` "hill"), `#411 אחז` (`Ahaz` ~42x beats ~68x `אָחַז` "seize"), `#433 נבל` (`Nabal` ~22x beats `נֶבֶל` "skin-bag/lyre", `נָבָל` "fool", `נָבֵל` "wilt"), `#453 נבט` (`Nebat` ~25x beats ~69x `נָבַט` "look"), `#467 חנן` (`Chanan` ~12x beats ~78x `חָנַן` "show favor").
2. **Foreign inflected/prefixed/suffixed forms hijacking base lemmas (8)**: `#198 כלה` (`כֻּלֹּה` "all of it" beats `כָּלָה` "finish/cease" ~207x), `#273 שחה` (2x `qal perfect 3fs of שׁוּחַ` "she sank" beats ~172x `שָׁחָה` "bow down"), `#399 ידה` (`יָדָהּ` "her hand" ~52x beats ~114x `יָדָה` "give thanks/praise"), `#424 במה` (`בַּמֶּה` "by what?" ~23x beats ~103x `בָּמָה` "high place"), `#438 קראה` (`קָרְאָה` "she called" ~26x beats ~130x `קִרְאָה` / `לִקְרַאת` "to meet"), `#442 מ` (apocopated `מָה` "what?" hijacks proclitic `prefix:m` `מִ־` "from, out of, than"), `#470 שמם` (`שְׁמָם` "their name" ~17x beats ~92x `שָׁמֵם` "be desolate"), `#493 מהר` (`מֵהַר` "from a mountain" ~15x beats ~64x `מָהַר` "hurry" / `מַהֵר` "quickly").
3. **Aramaic homograph hijacking Hebrew headword (1)**: `#115 ענה` (Aramaic `עֲנָה` ~31x beats ~315x Hebrew `עָנָה` "answer, respond").
4. **Minor lexical homograph displacing dominant high-frequency word (22)**: `#035 עלה` (`עֹלָה` "burnt offering" ~286x vs `עָלָה` "go up" ~890x), `#047 מות` (`מָוֶת` "death" ~160x vs `מוּת` "die" ~840x), `#088 ילד` (`יֶלֶד` "lad" ~89x vs `יָלַד` "bear/beget" ~495x), `#092 פה` (`פֹּה` "here" ~82x vs `פֶּה` "mouth" ~497x), `#102 נגד` (`נֶגֶד` "opposite" ~151x vs `נָגַד` / `הִגִּיד` "declare/tell" ~370x), `#154 זכר` (`זָכָר` "male" ~82x vs `זָכַר` "remember" ~235x), `#201 רבה` (`רַב` "abundant", already at `#080`, vs `רָבָה` "multiply/increase" ~226x), `#205 שלם` (`שָׁלֵם` "complete" ~27x vs `שָׁלַם` "complete/repay" ~116x), `#206 ישע` (`יֶשַׁע` "deliverance" ~36x vs `יָשַׁע` / `הוֹשִׁיעַ` "save" ~205x), `#211 שבר` (`שֶׁבֶר` "fracture" ~44x vs `שָׁבַר` "break" ~149x), `#259 שאר` (`שְׁאָר` "remnant" ~26x vs `שָׁאַר` "remain" ~135x), `#279 כבד` (`כָּבֵד` "heavy" ~40x vs `כָּבַד` "be heavy/honor" ~114x), `#291 בטח` (`בֶּטַח` "safety" ~43x vs `בָּטַח` "trust" ~120x), `#314 נגש` (`נָגַשׂ` "oppress" ~23x vs `נָגַשׁ` "draw near" ~125x), `#315 חרש` (`חָרָשׁ` "artisan" ~36x vs `חָרַשׁ` "plow/engrave/be silent" ~118x), `#324 אמן` (`אָמֵן` "amen" ~30x vs `אָמַן` "believe/be faithful" ~108x), `#365 שלך` (2x `שָׁלָךְ` "pelican/cormorant" vs ~125x `שָׁלַךְ` / `הִשְׁלִיךְ` "throw"), `#430 שכל` (`שֶׂכֶל` "insight" ~16x vs `שָׂכַל` "understand/prosper" ~63x), `#454 שית` (7x `שַׁיִת` "briers/thorns" vs ~84x `שִׁית` "put/set"), `#475 אסר` (11x `אֱסָר` "vow" vs ~71x `אָסַר` "bind/imprison"), `#497 חול` (`חוֹל` "sand" ~23x vs `חוּל` "whirl/writhe/wait" ~62x), `#500 חזה` (`חֹזֶה` "seer" ~22x vs `חָזָה` "see/behold" ~54x).

| #Index | Rank | Word | Actual DB `S0` (and `ipa`) | Expected `S0` |
| --- | --- | --- | --- | --- |
| `#035` | R35 | `עלה` | `[noun] עֹלָה: a step ...; usually a holocaust` (`ipa=עָלָה`) | `[verb] עָלָה: to ascend, go up` (`S1`) |
| `#047` | R47 | `מות` | `[noun] מָוֶת: death` (`ipa=מוּת`) | `[verb] מוּת: to die` (`S1`) |
| `#088` | R88 | `ילד` | `[noun] יֶלֶד: something born, i.e. a lad or offspring` (`ipa=יָלַד`) | `[verb] יָלַד: to bear young; beget` (`S1`) |
| `#092` | R92 | `פה` | `[adv] פֹּה: this place (French ici), i.e. here or hence` (`ipa=פֶּה`) | `[noun] פֶּה: the mouth` (`S1`) |
| `#102` | R102 | `נגד` | `[prep] נֶגֶד: a front ... over against or before` (`ipa=נָגַד`) | `[verb] נָגַד: to tell, announce, declare` (`S3`) |
| `#107` | R107 | `נכה` | `[name] פַּרְעֹה נְכֹה: Paroh-Nekoh (or -Neko), an Egyptian king` (`ipa=נְכֹה`) | `[verb] נָכָה: to strike, smite` (`S2`) |
| `#115` | R115 | `ענה` | `[verb] עֲנָה: (Aramaic) answer` (`ipa=עָנָה`) | `[verb] עָנָה: to heed, respond, answer` (`S1`) |
| `#154` | R154 | `זכר` | `[noun] זָכָר: ... a male` (`ipa=זָכַר`) | `[verb] זָכַר: to remember, mention` (`S1`) |
| `#198` | R198 | `כלה` | `[noun] construct + 3ms suffix of כֹּל` (`ipa=כָּלָה`) | `[verb] כָּלָה: to end, cease, finish, consume` (`S1`) |
| `#201` | R201 | `רבה` | `[adj] רַב: abundant` (`ipa=רַבָּה`) | `[verb] רָבָה: to increase, multiply` (`S3`) |
| `#202` | R202 | `אסף` | `[name] אָסָף: Asaph, the name of three Israelites...` (`ipa=אָסַף`) | `[verb] אָסַף: to gather, assemble` (`S1`) |
| `#205` | R205 | `שלם` | `[adj] שָׁלֵם: complete; especially friendly` (`ipa=שָׁלַם`) | `[verb] שָׁלַם: to be safe, complete, repay` (`S1`) |
| `#206` | R206 | `ישע` | `[noun] יֶשַׁע: liberty, deliverance, prosperity` (`ipa=יָשַׁע`) | `[verb] יָשַׁע: to save, deliver` (`S1`) |
| `#211` | R211 | `שבר` | `[noun] שֶׁבֶר: a fracture, figuratively, ruin...` (`ipa=שָׁבַר`) | `[verb] שָׁבַר: to break, burst` (`S1`) |
| `#225` | R225 | `כון` | `[name] Kun, a place in Syria` (`ipa=כּוּן`) | `[verb] כּוּן: to establish, set up, prepare` (`S1`) |
| `#259` | R259 | `שאר` | `[noun] שְׁאָר: a remainder` (`ipa=שָׁאַר`) | `[verb] שָׁאַר: to remain, be left` (`S4`) |
| `#273` | R273 | `שחה` | `[verb] qal perfect 3fs of שׁוּחַ: to sink` (`ipa=שָׁחָה`) | `[verb] שָׁחָה: to prostrate, bow down` (`S2`) |
| `#279` | R279 | `כבד` | `[adj] כָּבֵד: heavy...` (`ipa=כָּבַד`) | `[verb] כָּבַד: to be heavy, honor` (`S2`) |
| `#291` | R291 | `בטח` | `[noun] בֶּטַח: ... safety ... safely` (`ipa=בָּטַח`) | `[verb] בָּטַח: to trust, be confident` (`S1`) |
| `#304` | R304 | `חנה` | `[name] חַנָּה: Channah, an Israelitess` (`ipa=חָנָה`) | `[verb] חָנָה: to encamp, pitch a tent` (`S1`) |
| `#306` | R306 | `צר` | `[name] צֹר: Tsor, a place in Palestine` (`ipa=צַר`) | `[noun] צַר: adversary, distress, narrow` (`S1`) |
| `#314` | R314 | `נגש` | `[verb] נָגַשׂ: to drive ... tax, harass, tyrannize` (`ipa=נָגַשׁ`) | `[verb] נָגַשׁ: to draw near, approach` (`S1`) |
| `#315` | R315 | `חרש` | `[noun] חָרָשׁ: a fabricator or any material` (`ipa=חָרַשׁ`) | `[verb] חָרַשׁ: to plow, engrave, be silent` (`S2`) |
| `#324` | R324 | `אמן` | `[adv] אָמֵן: sure; ... adverb, truly` (`ipa=אָמַן`) | `[verb] אָמַן: to confirm, be faithful, believe` (`S1`) |
| `#365` | R365 | `שלך` | `[noun] שָׁלָךְ: bird of prey ... the pelican` (`ipa=שָׁלַךְ`) | `[verb] שָׁלַךְ: to throw, cast` (`S1`) |
| `#398` | R398 | `גבעה` | `[name] Gibah; the name of three places in Palestine` (`ipa=גִּבְעָה`) | `[noun] גִּבְעָה: a hill, hillock` (`S1`) |
| `#399` | R399 | `ידה` | `[noun] construct + 3fs suffix of יָד: hand...` (`ipa=יָדָהּ`) | `[verb] יָדָה: to give thanks, praise, confess` (`S1`) |
| `#411` | R411 | `אחז` | `[name] אָחָז: Achaz, the name of a Jewish king...` (`ipa=אָחַז`) | `[verb] אָחַז: to seize, grasp` (`S1`) |
| `#424` | R424 | `במה` | `[pron] preposition of מָה: what?...` (`ipa=בַּמֶּה`) | `[noun] בָּמָה: high place, elevation` (`S1`) |
| `#430` | R430 | `שכל` | `[noun] שֶׂכֶל: intelligence; by implication, success` (`ipa=שָׂכַל`) | `[verb] שָׂכַל: to be prudent, understand, prosper` (`S1`) |
| `#433` | R433 | `נבל` | `[name] נָבָל: Nabal, an Israelite` (`ipa=נֶבֶל`) | `[noun] נֶבֶל: skin-bag; lyre` / `[adj] נָבָל: foolish` (`S2`/`S1`) |
| `#438` | R438 | `קראה` | `[verb] qal perfect 3fs of קָרָא: to call out to...` (`ipa=קָרְאָה`) | `[noun] קִרְאָה: an encountering` (`לִקְרַאת` "to meet", `S1`) |
| `#442` | R442 | `מ` | `[pron] מָה: what?; how?; why?...` (`ipa=מָה`) | `[prep] מִ־: from, out of, than` (`S1`) |
| `#453` | R453 | `נבט` | `[name] נְבָט: Nebat, the father of Jeroboam I` (`ipa=נָבַט`) | `[verb] נָבַט: to look intently at` (`S1`) |
| `#454` | R454 | `שית` | `[noun] שַׁיִת: scrub or trash ... weeds or briers` (`ipa=שִׁית`) | `[verb] שִׁית: to put, set, place` (`S1`) |
| `#467` | R467 | `חנן` | `[name] חָנָן: Chanan, the name of seven Israelites` (`ipa=חָנַן`) | `[verb] חָנַן: to show favor, be gracious` (`S2`) |
| `#470` | R470 | `שמם` | `[noun] construct + 3mp suffix of שֵׁם` (`ipa=שְׁמָם`) | `[verb] שָׁמֵם: to be desolate, appalled` (`S1`) |
| `#475` | R475 | `אסר` | `[noun] אֱסָר: an obligation or vow (of abstinence)` (`ipa=אָסַר`) | `[verb] אָסַר: to bind, tie, imprison` (`S1`) |
| `#493` | R493 | `מהר` | `[noun] preposition + construct of הַר: a mountain...` (`ipa=מֵהַר`) | `[verb] מָהַר: to hurry` / `[adv] מַהֵר: quickly` (`S2`/`S1`) |
| `#497` | R497 | `חול` | `[noun] חוֹל: sand` (`ipa=חוּל`) | `[verb] חוּל: to twist, whirl, writhe, wait` (`S1`) |
| `#500` | R500 | `חזה` | `[noun] חֹזֶה: a beholder in vision` (`ipa=חָזָה`) | `[verb] חָזָה: to see, behold` (`S2`) |

*Downstream starter-wordlist impact*: `ReaderApp/languages/hbo/content/starter/wordlist.json` directly inherits these `S0`/`ipa` inversions from `dictionary-hbo.db`, mis-tagging e.g. `R143 פי` (`pos=adv` instead of `noun`), `R149 ויעל` / `R185 הוליד` / `R187 וימת` / `R462 יכלו` / `R706 מושיע` / `R728 הודו` / `R776 וישלך` / `R1056 אשית` / `R1345 אסורים` (`pos=noun` instead of `verb`), `R210 ויך` (`vocalized=נְכֹה`), `R499 מהר` (`vocalized=מֵהַר`), `R508 הבמות` (`vocalized=בַּמֶּה, pos=pron`), `R1203 שמם` (`vocalized=שְׁמָם, pos=noun`), and `R1440 לקראתנו` (`vocalized=קָרְאָה, pos=verb`).

---

### 2. Wrong Part of Speech (`wrong_pos`: 10)

Ten top-500 common words carry `S0.pos = 'name'` due to proper-noun hijacks at `sort_order=0`:

| #Index | Rank | Word | Actual `S0.pos` & Gloss | Expected `S0.pos` |
| --- | --- | --- | --- | --- |
| `#107` | R107 | `נכה` | `name` — `פַּרְעֹה נְכֹה: Paroh-Nekoh (or -Neko), an Egyptian king` | `verb` (`נָכָה` "to strike") |
| `#202` | R202 | `אסף` | `name` — `אָסָף: Asaph, the name of three Israelites...` | `verb` (`אָסַף` "to gather") |
| `#225` | R225 | `כון` | `name` — `Kun, a place in Syria` | `verb` (`כּוּן` "to establish") |
| `#304` | R304 | `חנה` | `name` — `חַנָּה: Channah, an Israelitess` | `verb` (`חָנָה` "to encamp") |
| `#306` | R306 | `צר` | `name` — `צֹר: Tsor, a place in Palestine` | `noun` / `adj` (`צַר` "adversary, narrow") |
| `#398` | R398 | `גבעה` | `name` — `Gibah; the name of three places in Palestine` | `noun` (`גִּבְעָה` "hill") |
| `#411` | R411 | `אחז` | `name` — `אָחָז: Achaz, the name of a Jewish king...` | `verb` (`אָחַז` "to seize") |
| `#433` | R433 | `נבל` | `name` — `נָבָל: Nabal, an Israelite` | `noun` / `adj` / `verb` (`נֶבֶל` / `נָבָל`) |
| `#453` | R453 | `נבט` | `name` — `נְבָט: Nebat, the father of Jeroboam I` | `verb` (`נָבַט` "to look") |
| `#467` | R467 | `חנן` | `name` — `חָנָן: Chanan, the name of seven Israelites` | `verb` (`חָנַן` "to favor") |

*Non-blocking POS notes*: None of the 500 `S0` rows have NULL/invalid POS or a direct lexical contradiction (`S0.pos` vs `S0.gloss`), though `19` secondary senses (`S1+`) in the top 500 inherit duplicate Strong's glosses under a mismatched secondary `LexicalIndex` POS (e.g., `#076 קום` `S2:[name] to rise...`, `#083 שום` `S3:[noun] to put...`, `#172 פקד` `S1:[noun] to visit...`, `#499 המון` `S1:[verb] a noise, tumult...`), and Strong's cardinal numbers (`שנים`, `שלוש`, `חמש`, etc.) map `Ac` → `noun` rather than `num` (`LEXICAL_POS` maps only `Ao` → `num`).

---

### 3. Broken Lemma or Inflection Link (`broken_lemma_or_inflection_link`: 0)

**0 issues found** in the 500 sampled entries (and 0 structural target errors DB-wide).

- All `45,026` `inflections` rows point to valid `entries` with senses (`0` orphans, `0` zero-sense targets, `0` self-loops, `0` `table-tags`, `0` `error-unrecognized-form`; `1,619` rows use generic `type='form'`).
- Every `form-of` gloss in the top 500 (`#198 כלה`, `#247 מעל`, `#254 שני`, `#273 שחה`, `#399 ידה`, `#424 במה`, `#438 קראה`, `#448 עשו`, `#470 שמם`, `#493 מהר`) targets an existing `entries` row with senses.
- All `3,042` `related_forms` rows fold cleanly (`foldHbo`) to existing `entries`.

---

### 4. Junk Entry (`junk_entry`: 0)

**0 issues found** in the 500 sampled entries.

Every sampled entry is a real Biblical Hebrew / Biblical Aramaic word or proclitic prefix (`ל`, `ב`, `מ`), with `100.0%` `entries.ipa` coverage (`0` missing across all `6,248` entries) and `99.6%` `entries.etymology` coverage in the top 500 (`#010 ל` and `#030 ב` have `NULL` etymology as proclitic prefixes).

---

### 5. Encoding Problem (`encoding_problem`: 1)

| #Index | Rank | Word | Field & Issue | Expected |
| --- | --- | --- | --- | --- |
| `#077` | R77 | `ירושל͏ם` | `entries.word` (`U+05D9 U+05E8 U+05D5 U+05E9 U+05DC U+034F U+05DD`), `entries.ipa` (`יְרוּשָׁלִַ͏ם`), and `15` `inflections.lemma` rows contain stray `U+034F` (`COMBINING GRAPHEME JOINER`) from WLC/Strong's `H3389` perpetuum ketiv/qere | Clean `ירושלם` headword key and `יְרוּשָׁלַיִם` / `יְרוּשָׁלִַם` with `U+034F` stripped |

Because `foldHbo` (`foldWord`) strips Hebrew marks (`\u0591-\u05C7`) without stripping `U+034F`, `H3389` became a separate polluted headword at `R77` (`ירושל͏ם`), receiving incoming `inflections` from clean `ירושלם` (`ירושלם -> ירושל͏ם`), while clean `ירושלם` sits separately at `R1192` (and also leaks `U+034F` into `senses.id=2890`). Everywhere else across all `6,248` entries, `9,761` senses, `45,026` inflections, `3,042` related forms, `4,811` `he_root_words`, and `39,525` `he_readings`, there are **0** occurrences of `U+FFFD`, mojibake, HTML entities, wiki markup, non-NFC keys, or stray control/bidi characters.

---

## Top-500 Coverage & Extra-Table Health

- **Raw top-500 lemma resolution**: **500 / 500 (100.0%)** (`500` exact headword hits from `entries.rank` `1`–`500` of `6,223` ranked entries; `0` unresolved).
- **Starter surface-form resolution (`ReaderApp/languages/hbo/content/starter/wordlist.json`)**:
  - **Top 500 surface tokens**: **500 / 500 (100.0%)** (`345` exact + `155` via `inflections`, `0` misses, `0` lemma mismatches against `wordlist.json`'s `lemma` column).
  - **Full 2,000 starter tokens**: **2,000 / 2,000 (100.0%)** (`1,164` exact + `836` via `inflections`, `0` misses, `0` lemma mismatches).
- **`he_root_words` (`4,811` rows, `1,761` distinct roots, `3,842` distinct words)**: All `4,811` rows have non-empty `gloss`, `root`, and `root_key`; columns `binyan`, `translit`, `past3ms`, `infinitive`, `present_ms`, `future3ms` are `NULL` across all `4,811` rows (intentionally unused for `hbo` vs `he`).
- **`he_readings` (`39,525` rows)**: `31,119` unambiguous (`ambiguous=0`) + `8,406` ambiguous (`ambiguous=1`); covers `482 / 500` top-500 entries (`18` missing are mostly plene Strong's headwords like `אהרון`, `פלשתי`, `לויי`, `כשדי`, proclitics `ל`/`ב`/`מ`, or `U+034F` `ירושל͏ם`).

---

## Full-DB Structural & Strong's Artifacts Summary

Across all `6,248` entries, `9,761` senses, `45,026` inflections, and `3,042` related forms in `dictionary-hbo.db`:

| Check | Count | Notes |
| --- | --- | --- |
| `entries` with `rank IS NOT NULL` | `6,223` | `25` Strong's entries unattested in WLC have `rank IS NULL` |
| Zero-sense entries / empty gloss / NULL POS | `0` / `0` / `0` | Clean relational integrity |
| Orphaned / zero-sense-target / self-loop inflections | `0` / `0` / `0` | `1,619` rows use generic `type='form'` |
| Missing `entries.ipa` / missing `entries.etymology` | `0` / `9` | Only proclitic prefixes (`ל`, `ב`, `כ`, `ה`) + 5 suffixed forms lack `etymology` |
| `U+034F` (`COMBINING GRAPHEME JOINER`) hits | `1` / `1` / `1` / `15` | `1` entry (`#077`), `1` `ipa`, `1` `sense` (`id=2890`), `15` `inflections.lemma` |
| `S0.pos` vs `S0.gloss` contradictions (full DB) | `18` | `0` in top 500; `8` `noun`-on-verb (`רז`, `יעט`, `תקל`, `חשח`, etc.), `3` `verb`-on-noun, `7` uncapitalized `name` (`מול`, `רפה`, `שפן`, `מלוא`, `קוא`, etc.) |
| Strong's `defs` keyword-list fallback / raw ref numbers | `~10+` / `26` | e.g., `#028 יד` (`hand; open; ... closed`), `#102 נגד` `S3`, `#380 אחות` (`[like 251number 250, corrected to 251]`), `#203 חסד` (`compare 2603`); `11` senses have unbalanced parentheses (`5` in top 500) |

---

## Actionable Recommendations

1. **Sort `contributions` by total WLC frequency and block foreign form hijacks in `scripts/lib/hbo-dictionary.ts`**:
   - Rank own lemmas (`lemma.key === key`) by total `lemma.count` (falling back to `ownWeight` only for genuine bare-surface ties like `#027 שם`), and prevent `foreign` prefixed/suffixed/conjugated forms (`#198 כלה`, `#273 שחה`, `#399 ידה`, `#424 במה`, `#438 קראה`, `#442 מ`, `#470 שמם`, `#493 מהר`) from displacing an entry's own base lemma (`entries.ipa` already uses `top.pointed`, proving `lemma.count` already picks the right primary lemma for almost every word!).
   - Demote `aramaic` lemmas behind Hebrew lemmas when Hebrew `lemma.count` dominates (`#115 ענה`), and prevent rare proper nouns (`#107 נכה`, `#202 אסף`, `#225 כון`, `#304 חנה`, `#306 צר`, `#398 גבעה`, `#411 אחז`, `#433 נבל`, `#453 נבט`, `#467 חנן`) from taking `S0` ahead of far more frequent core verbs/nouns.
   - Then re-run `scripts/build-starter-wordlist.ts` so `languages/hbo/content/starter/wordlist.json` picks up the corrected `vocalized` and `pos` fields.
2. **Strip `U+034F` (`COMBINING GRAPHEME JOINER`) in `scripts/lib/hbo-sources.ts` / `foldHbo`**:
   - Strip `\u034F` in `innerText()` and `foldWord()` so `H3389` (`יְרוּשָׁלַיִם` / `יְרוּשָׁלִַם`) merges cleanly under `ירושלם` at `R77` instead of creating a split polluted `ירושל͏ם` headword.
3. **Expand bare Strong's numbers in `strongGloss` & map `Ac` → `num` in `LEXICAL_POS`**:
   - Apply the `H\d+` cross-reference expansion (or strip raw Strong's editorial brackets like `[like 251number 250, corrected to 251]`, `[compare 2603]`, `(as in 6864)`) in `strongGloss()`, fix `defs.join('; ')` when `meaning > 200` chars (or raise `MAX_GLOSS`), and map `Ac: 'num'` in `LEXICAL_POS`.
