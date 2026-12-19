# The Canonical Qurans

The Quran as read by its ten canonical readers, each reading as two transmitters passed it on, plus
Warsh's transmission by the line of al-Asbahani: 21 texts, each in five file formats.

## The 21 texts

Each file is named for its reader and transmitter, and has the same name in every folder.

| File name | Reader | Transmitter |
|---|---|---|
| `01_Abu_Amr_Duri` | Abu Amr | Duri |
| `02_Abu_Amr_Susi` | Abu Amr | Susi |
| `03_Abu_Jafar_Ibn_Jammaz` | Abu Jafar | Ibn Jammaz |
| `04_Abu_Jafar_Ibn_Wardan` | Abu Jafar | Ibn Wardan |
| `05_Asim_Hafs` | Asim | Hafs |
| `06_Asim_Shubah` | Asim | Shubah |
| `07_Hamzah_Khalaf` | Hamzah | Khalaf |
| `08_Hamzah_Khallad` | Hamzah | Khallad |
| `09_Ibn_Amir_Hisham` | Ibn Amir | Hisham |
| `10_Ibn_Amir_Ibn_Dhakwan` | Ibn Amir | Ibn Dhakwan |
| `11_Ibn_Kathir_Bazzi` | Ibn Kathir | Bazzi |
| `12_Ibn_Kathir_Qunbul` | Ibn Kathir | Qunbul |
| `13_Khalaf_Ashir_Idris` | Khalaf Ashir | Idris |
| `14_Khalaf_Ashir_Ishaq` | Khalaf Ashir | Ishaq |
| `15_Kisai_Abu_Harith` | Kisai | Abu Harith |
| `16_Kisai_Duri` | Kisai | Duri |
| `17_Nafi_Qalun` | Nafi | Qalun |
| `18_Nafi_Warsh` | Nafi | Warsh |
| `19_Nafi_Warsh_Tariq_Asbahani` | Nafi | Warsh, by the line of Asbahani |
| `20_Yaqub_Rawh` | Yaqub | Rawh |
| `21_Yaqub_Ruways` | Yaqub | Ruways |

## The formats

| Folder | What it holds |
|---|---|
| `Markdown` | Each text as plain text, one verse to a line, labelled chapter:verse, with a heading for each chapter that names it in Arabic, English and Japanese. |
| `PDF` | Each text laid out for reading, each chapter on its own page, with a contents list. Each PDF also carries its Markdown file inside it: see the [PDF folder's read-me](PDF/README.md). |
| `TSV` | Each text as a table, one row per word. |
| `JSON_and_JSONL/JSON` | Each text as one JSON document: its chapters hold their verses, and the verses hold their words. |
| `JSON_and_JSONL/JSONL` | Each text as JSON Lines, one line per word. |

For every word, the TSV, JSON and JSONL give:

- its running number in the text (`i`);
- its chapter (`surah`) and its verse (`aya`);
- the word with all its marks (`word`);
- its rasm (`rasm`): the bare letters, without their dots or any marks.

The words of a chapter's opening line, the basmala, are marked `basmala` in the TSV and JSONL, with
verse number 0. The JSON keeps them in a list of their own.

Each of these three formats comes in two versions. `Text` has the words in Arabic script. `Unicode`
has each word and its rasm written as the codes of its characters (for example `U+0628 U+0650`),
which shows marks too small to see and the one invisible character the texts use.

## Licence

The files are under the MIT License (see [LICENSE](LICENSE)). The PDFs' Arabic font, Riwayat Naskh,
is a changed copy of Noto Naskh Arabic, under the SIL Open Font License.
