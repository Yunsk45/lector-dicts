# lector-dicts

On-device dictionaries for Tesselang, published as release assets. The app
downloads a dictionary on demand and checks it against the pin in its
`dict.env`.

This repository holds no code. Each release holds one SQLite dictionary, and
its release notes name the sources and the dump it was built from.

## Licence

Most dictionaries are built from the kaikki.org Wiktionary dump (Wiktionary
contributors, extracted by wiktextract). They are shared under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), with no
warranty. The full licence text is in [LICENSE](LICENSE).

Some dictionaries also use other sources:

- `grc` (Ancient Greek): inflected forms and lemma ranks from
  [MorphGNT](https://github.com/morphgnt/sblgnt) (morphological parsing,
  CC BY-SA 3.0) of the SBL Greek New Testament (SBLGNT, copyright 2010 Society
  of Biblical Literature and Logos Bible Software, CC BY 4.0), and fallback
  glosses from the
  [Dodson Greek-English Lexicon](https://github.com/biblicalhumanities/Dodson-Greek-Lexicon)
  (CC0).
- `zh` (Chinese): the Traditional-to-Simplified map from
  [OpenCC](https://github.com/BYVoid/OpenCC) (Apache-2.0), and the ranking of
  single-character readings from
  [pypinyin](https://github.com/mozillazg/python-pinyin) (MIT).

The exception is `hbo` (Biblical Hebrew), which uses no Wiktionary content. It
is built from the Open Scriptures Hebrew Bible
([morphhb](https://github.com/openscriptures/morphhb) and
[HebrewLexicon](https://github.com/openscriptures/HebrewLexicon), CC BY 4.0:
"Original work of the Open Scriptures Hebrew Bible available at
https://github.com/openscriptures/morphhb"), the Westminster Leningrad Codex
(public domain) and Strong's Hebrew Dictionary (public domain).
