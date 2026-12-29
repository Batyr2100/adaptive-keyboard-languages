# Third-party notices

## Czech – `cs-5.zip` (and the older `cs-4.zip`)
The Czech dictionary (`trie.bin`) and autocorrection table (`cz_corrections.bin`) are derived from:

1. **Hunspell cs_CZ** spelling dictionary, 2021 version, as shipped with LibreOffice,
   https://github.com/LibreOffice/dictionaries/tree/master/cs_CZ .
   Based on the Czech ispell dictionary by Petr Kolář and contributors, updated in 2021 by Miroslav Pošta.
   Licence: GNU General Public License, version 2 or (at your option) any later version, https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
2. **FrequencyWords** by Hermit Dave, Czech 2016 list, https://github.com/hermitdave/FrequencyWords (content/2016/cs),
   built from the OpenSubtitles 2016 corpus (OPUS). Words seen at least 5 times were used.
   Licence: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/

Changes: selected word forms, removed accents to form key paths, stored them as a prefix tree, and built a table
mapping unaccented spellings to the most frequent accented Czech word. The adapted files remain under the licences above.

## German, Italian, Spanish – `de-1.zip`, `it-1.zip`, `es-1.zip`
Adapted from **FrequencyWords** by Hermit Dave (2018 lists, commit `525f9b560de45753a5ea01069454e72e9aa541c6`),
https://github.com/hermitdave/FrequencyWords , built from the OpenSubtitles2018 corpus (OPUS, http://opus.nlpl.eu/OpenSubtitles2018.php).
Licence: CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/

Changes: kept lower-case words occurring at least 10 times, removed accents to form key paths, stored them as a prefix tree.
These adapted word lists remain under CC BY-SA 4.0.

Each pack also contains a readable `SOURCE.txt` with its attribution.
