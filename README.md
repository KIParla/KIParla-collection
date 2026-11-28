# KIParla-collection

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

## The collection

The KIParla collection results from the merging of the available modules.

At the moment, available modules are:

| Module       | repository                              |
| ------------ | --------------------------------------- |
| KIP          | https://github.com/KIParla/KIP          |
| ParlaBO      | https://github.com/KIParla/ParlaBO      |
| ParlaTO      | https://github.com/KIParla/ParlaTO      |
| KIPasti      | https://github.com/KIParla/KIPasti      |
| ParlaBZ      | https://github.com/KIParla/ParlaBZ      |
| Stra-ParlaBO | https://github.com/KIParla/Stra-ParlaBO |
| Stra-ParlaTO | https://github.com/KIParla/Stra-ParlaTO |

Should you find inconsistencies in the data, please refer to the [original module](./modules.md) to correct them.
This is not a working environment, it is purely meant as a joint repository for consultation.

### Size of the collection

Hours are the total duration of the recorded conversations (from `duration` in the conversation metadata); linguistic tokens are the rows of type `linguistic` in the verticalized files (pauses, nonverbal behaviors, unintelligible spans and errors are not counted). Figures refer to the module releases the current collection is built from.

| Module       | Conversations | Hours | Linguistic tokens |
| ------------ | ------------: | ----: | ----------------: |
| KIP          |           121 |  69.4 |           582,985 |
| ParlaBO      |            85 |  65.7 |           617,878 |
| ParlaTO      |            67 |  49.5 |           485,904 |
| KIPasti      |            63 |  42.8 |           411,548 |
| ParlaBZ      |            10 |   5.3 |            51,217 |
| Stra-ParlaBO |            84 |  67.9 |           599,297 |
| Stra-ParlaTO |            82 |  48.5 |           437,975 |
| **KIParla collection** |   **496** | **341.3** |     **3,108,589** |

The collection total is lower than the sum of the modules (512 conversations, 349.1 hours, 3,186,804 tokens) because 16 conversations (TOD2001-TOD2016) belong to both KIP and ParlaTO and are counted only once.

## The aggregated corpus in NoSketch Engine

The `KIParla` corpus on NoSketch Engine is generated from this collection. Since the modules do not all provide the same information, **it only offers what every module offers**: the conversation code, type, duration (and duration range), participants, year, the presence of unidentified speakers, the annotation flag, and, for each transcription unit, the speaker's occupation, gender and age range, plus audio, time and error-report links. Word-level `lemma`/`upos` are also present.

What is specific to a module is available in the module's own NoSketch corpus, and is described in the module's README. Each corpus has an *annotation level* (0 base transcription, 1 with code variation, 2 with translation), explained in the [annotation levels](https://kiparla.github.io/docs-site/portal/1.0/nosketch/annotation-levels.html) page of the documentation, which each corpus links from its information page. `KIParla` is at level 0:

| Module       | Available only in the module's own corpus                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| KIP          | collection point; speaker's school region                                                                                      |
| KIPasti      | code variation (`contains_code_variation`, `variety`, `nonce`); collection point, collection region, macro region; languages; birth region, study level, L1 |
| ParlaBO      | code variation; collection point; languages; birth region, study level, L1                                                     |
| ParlaTO      | code variation; collection point; languages; birth region, study level                                                         |
| ParlaBZ      | speaker's school region and study level                                                                                        |
| Stra-ParlaBO | code variation; translation of the transcription units; community; collection point; languages; speaker's mother tongue, age of arrival and years in Italy; birth region, study level |
| Stra-ParlaTO | the same as Stra-ParlaBO                                                                                                       |

KIParla-collection follows the same rule as the aggregated corpus: language variation (the `#`, `#*`, `$`, `# ` and `#_` markers and the `code_variation` values) and translations are not included, neither in the aggregated corpus nor in the files of this repository (releases built before this rule still contain them). The module repositories keep the complete transcriptions.

## Repository organization

This repository contains:

* metadata for both speakers and conversations, in the [`metadata`](./metadata/) subfolder (see [metadata](#metadata) section below)
* descriptions of the set of transcription conventions used for this module ([Transcription conventions](./enriched-notation.md))

For each conversation you will find:

* `.eaf` file in [`eaf/`](./eaf/) folder: time-aligned enriched transcriptions (open with [ELAN]()).
* `.txt` file in [`linear-enriched/`](./linear-enriched/) folder: linearized enriched transcription.
* `.txt` file in [`linear-orthographic/`](./linear-orthographic/) folder: linearized transcription retaining only orthographic words.
* `.tsv` file in [`tsv/`](./tsv/) folder: verticalized version of the transcription, with enriched information decoupled from the text as features See [verticalized-content](#verticalized-content) for more information.

Linear files in [`linear-enriched/`](./linear-enriched/) and [`linear-orthographic/`](./linear-orthographic/) contain one Transcription Unit (TU) per line. Each line has two columns: the first is the speaker code, and the second is the transcription. TUs are sorted by their start time.

## Metadata

Each participant and each conversation are associated to a series of metadata, that can be found in the
[`metadata/participants.tsv`](metadata/participants.tsv) and [`metadata/conversations.tsv`](metadata/conversations.tsv) fils.
Metadata is to be interpreted as follows:

1. Participants metadata:
	- `code`: unique anonymized 5-char identifier for each participant. Unknown, occasional participants
	 to conversations are associated with a special `???` code.
	- `gender`: either `M` for masculine or `F` for feminine
	- `age-range`: 5 years range including the participant’s age.
	- `birth-region`: Italian region[^1] where the participant was born. If outside Italy, the label `estero` is used. For modules that only had `school-region` as a field, the available information is used as `birth-region`.
	- `occupation`: occupation of the participant, according to [ISTAT categories](https://professioni.istat.it/). For more information see [occupation label](./occupation-levels.md)
	- `study-level`: highest completed level of education[^3]
	- Additionally, the [`metadata/participants.tsv`](metadata/participants.tsv) also contains a `conversations` colum that summarizes the conversations in which the participant appears.

2. Conversations metadata:
   - `code`: unique identifier for conversation
   - `type`: type of interaction, for this module all conversation are `semistructured-interview`
   - `duration`: duration of the conversation, expressed in `hh:mm:ss` format
   - `participants-number`: number of participants in the conversation
   - `year`: year of collection
   - `collection-point`: two-letter code of the collection area: `BO` for Bologna for this module.
   - Additionally, the [`metadata/conversations.tsv`](metadata/conversations.tsv) also contains a `participants` field that recaps the codes of the participants to that conversation

[^1]: `abruzzo`, `basilicata`, `calabria`, `campania`, `emilia-romagna`, `friuli-venezia-giulia`, `lazio`, `liguria`, `lombardia`, `marche`, `molise`, `piemonte`, `puglia`, `sardegna`, `sicilia`, `toscana`, `trentino-alto-adige`, `umbria`, `valle-d-aosta`, `veneto`
[^3]: `elementary-school`, `liceo-diploma`, `middle-school`, `phd`, `technical-vocational-diploma`, `university-degree`, `university-degree-ongoing`

## Verticalized content

Conversations are also available in a vertical, pseudo-tokenized version in [`tsv/`](./tsv/).
Tokenization is obtained by validating the enriched transcription using custom [tools](https://github.com/LaboratorioSperimentale/kiparla-tools)and splitting on token boundaries: whitespaces, prosodic links (`=`), and apostrophes used for elision in Italian orthography. Each transcription-derived token is then documented on one row.

Each token is represented as 13 columns, as follows:

1. `token_id`: unique token identifier within the conversation
2. `speaker`: speaker `code` as it can be found in [`metadata/participants.tsv`](metadata/participants.tsv)
3. `tu_id`: progressive identifier assigned to transcription units
4. `span`: portion of the original enriched transcription containing the token
5. `form`: orthographic form of the token. This differs from the `span` as special symbols are stripped out and represented as `jefferson_feats`. Moreover, shortpauses (`(.)` in the transcription) are represented as `[PAUSE]` and unintelligible tokens (sequences of `x` in the transcription) are represented as `x`
6. `type`: one of
   - `linguistic`: everything that is considered to be a content linguistic token
   - `nonverbalbehavior` used for transcribed non verbal behaviors, such as laughing or sighing
   - `shortpause` that identify pauses
   - `unknown` that identify unintelligible spans in transcription
   - `error` is a residual class to mark cases where the transcription is not well formed according to enriched format. Therefore, the token is not analyzed and transcription will be corrected in future releases.
7. `jefferson_feats`: the column collects a list of word-level features derived from the transcription in enriched format. More specifically:
   - `SpaceAfter=No`: no whitespace between this token and the next (e.g., `l'` in `l'anno`)
   - `ProsodicLink=Yes`: a prosodic link (=) to the following token,
   - `Intonation` can assume values `Falling`, `Rising` or `WeaklyRising` and translates word final punctuation sign in enriched transcriptions (i.e., `.`, `?` and `,` respectively)
   - `Interrupted=Yes`: words interrupted in speech, transcribed with final, transcribed with final `~`
   - `Truncated=Yes`: truncated forms (e.g., `anda'` for `andare`, common in some Italian varieties)
   - `Volume` can assume values `High` or `Low` and translated uppercase and `°` of the enriched transcription respectively
8. `align`: alignment features for the first and last token of each TU, through `AlignBegin` and `AlignEnd` features expressed in milliseconds
9.  `prolongations`: positions of sound prolongations (colons `:`) within the word, encoded as a comma-separated list of `<char_id>x<count>` pairs
	- `char_id` is the zero-based index of the character in the token's orthographic form.
	- `count` is the number of consecutive colons immediately following that character in the original span
	- example: for span = `ese::mpio:`, its orthographic form is `esempio` and the prolongations field would assume value `2x2,6x1` (the 3rd letter `e` has 2 colons; the 7th letter `o` has 1 colon).
10. `pace`: marks whether the token participates in a fast or slow paced span within the word.
	- Format: `Fast=<char_id_start>-<char_id_end>` or `Slow=<char_id_start>-<char_id_end>`
	- Indices are zero-based, inclusive, and refer to character positions in form
11. `guesses`: character span(s) transcribed as uncertain (i.e., in round brackets in the enriched transcription).
	- Format: `<char_id_start>-<char_id_end>` (zero-based, inclusive, over form)
12. `overlaps`: comma-separated list of character spans participating in simultaneous speech, with an overlap group identifier.
	- Format: `<char_id_start>-<char_id_end>(<overlap_id>)`, where indices are are zero-based, inclusive indices over form and `overlap_id` is the progressive number of the overlapping group within the TU
	- Examples: the span `e[se]mp[i` would be encoded as `1-3(2),5-6(3)` meaning that characters from position one (inclusive) to three (exclusive) participate to span number 2 while the last character (with id 5) participates to the third overlapping span of the transcription unit. When the overlapping id was not decidable, a `?` is used

## Data access

Due to GDPR restrictions, pseudo-anonymized audio files (MP3) are available under a restricted-access license. To request access, please contact the corpus coordinators through the KIParla website and follow the provided procedure.

## How to cite

To cite the complete KIParla collection please include

> Caterina, M., Silvia, B., Massimo, C., Eugenio, G., & Francesco, S. (2019). KIParla corpus: a new resource for spoken Italian. In _Proceedings of the 6th Italian Conference on Computational Linguistics CLiC-it._

in your references

```bibtex
	@article{Caterina_KIParla_corpus_a_2019,
		author = {Caterina, Mauri and Silvia, Ballarè and Massimo, Cerruti and Eugenio, Goria and Francesco, Suriano},
		journal = {Proceedings of the 6th Italian Conference on Computational Linguistics CLiC-it.},
		title = {{KIParla corpus: a new resource for spoken Italian}},
		year = {2019}
	}
```


-----

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

<!-- [![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa] -->

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
