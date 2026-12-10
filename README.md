# Septuaginta

A reader for the Septuagint, the Greek Old Testament with the Apocrypha, in Greek: 52 books, with word lookups read through GoLearn.

Served at https://rookie2401.github.io/septuaginta/

This repository holds only the built site. It is the Septuagint edition of the shared Biblia reader (go-v0 source, `packages/biblia`,
source commit `9439d4e33654`, build `13d8756f8dd0`), built from a separate verified corpus.

## What has and has not been checked

- The text is Sir Lancelot Brenton's Greek text (London: Samuel Bagster and Sons) in the transcription published by eBible.org
  (`grcbrent`), which is in the public domain. The year 1851 is the digital copy's; no 1851 title page was seen.
- It is a reading text, not a modern critical edition, and has no apparatus.
- The digital copy has typing slips. 989 were corrected to the reading of the printed page and each is logged with the corpus; 4 were
  read by eye and 985 were found by comparing machine readings of two scans of the printed edition. Fifteen of fifteen sampled
  corrections were confirmed on the page images. **Other slips remain, and the punctuation was not compared.**
- Chapter and verse numbers are those of the digital copy, a modern Septuagint numbering. They differ in places from the numbers
  Brenton prints.
- Greek words are read by the analyser GoLearn built for the Greek New Testament. Measured on the whole text (577,384 words): 89.20 %
  have a reading, 1.67 % a guessed one, 9.13 % none. That is a count of readings offered, not a check that each is right.
  **Nothing here has been reviewed by a Septuagint scholar.**

The same limits are shown in the app under Sources, and [`data/el/SOURCES.json`](data/el/SOURCES.json) travels with the text.

## Sources and licences

- **Greek text:** Brenton's Septuagint, eBible.org `grcbrent`, public domain. The file used, its checksum and the statement of
  changes are in [`data/el/SOURCES.json`](data/el/SOURCES.json).
- **Koine forms:** [MorphGNT: SBLGNT Edition](https://github.com/morphgnt/sblgnt) (morphology
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)), grouped into a compact index, with glosses from the
  public-domain Dodson, Abbott-Smith and Strong's lexicons.
- **Other Greek word forms and tables:** Ancient and Modern Greek entries from Wiktionary contributors, via
  [kaikki.org](https://kaikki.org/), rearranged into sharded JSON and offered under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Fonts:** EB Garamond and Frank Ruhl Libre, SIL Open Font License 1.1; see [`fonts/FONTS.md`](fonts/FONTS.md) and the licence
  files beside it.

The licence of the application code has not been decided; no code licence file is included.
