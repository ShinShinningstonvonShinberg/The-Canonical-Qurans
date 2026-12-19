# The Canonical Qurans

[日本語](#日本語)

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

---

## 日本語

正統とされる十人の読誦者のクルアーンを、各読誦者につき二人の伝承者が伝えた形で収め、さらにアスバハーニーの経路によるワルシュの伝承を加えました。全21テキストを、それぞれ五つのファイル形式で収めています。

### 21のテキスト

各ファイルは読誦者と伝承者の名前で名づけられ、どのフォルダでも同じ名前です。

| ファイル名 | 読誦者 | 伝承者 |
|---|---|---|
| `01_Abu_Amr_Duri` | アブー・アムル | ドーリー |
| `02_Abu_Amr_Susi` | アブー・アムル | スースィー |
| `03_Abu_Jafar_Ibn_Jammaz` | アブー・ジャアファル | イブン・ジャンマーズ |
| `04_Abu_Jafar_Ibn_Wardan` | アブー・ジャアファル | イブン・ワルダーン |
| `05_Asim_Hafs` | アースィム | ハフス |
| `06_Asim_Shubah` | アースィム | シュウバ |
| `07_Hamzah_Khalaf` | ハムザ | ハラフ |
| `08_Hamzah_Khallad` | ハムザ | ハッラード |
| `09_Ibn_Amir_Hisham` | イブン・アーミル | ヒシャーム |
| `10_Ibn_Amir_Ibn_Dhakwan` | イブン・アーミル | イブン・ザクワーン |
| `11_Ibn_Kathir_Bazzi` | イブン・カスィール | バッズィー |
| `12_Ibn_Kathir_Qunbul` | イブン・カスィール | クンブル |
| `13_Khalaf_Ashir_Idris` | ハラフ・アーシル | イドリース |
| `14_Khalaf_Ashir_Ishaq` | ハラフ・アーシル | イスハーク |
| `15_Kisai_Abu_Harith` | キサーイー | アブー・ハーリス |
| `16_Kisai_Duri` | キサーイー | ドーリー |
| `17_Nafi_Qalun` | ナーフィイ | カールーン |
| `18_Nafi_Warsh` | ナーフィイ | ワルシュ |
| `19_Nafi_Warsh_Tariq_Asbahani` | ナーフィイ | ワルシュ（経路：アスバハーニー） |
| `20_Yaqub_Rawh` | ヤアクーブ | ラウフ |
| `21_Yaqub_Ruways` | ヤアクーブ | ルワイス |

### ファイル形式

| フォルダ | 内容 |
|---|---|
| `Markdown` | 各テキストのプレーンテキスト版。1行に1節で、「章:節」の番号付き。各章の見出しには、章の名前をアラビア語・英語・日本語で記しています。 |
| `PDF` | 各テキストを読むために組版したもの。各章は新しいページから始まり、目次が付いています。各PDFには、そのMarkdownファイルも添付されています。詳しくはPDFフォルダの[README](PDF/README.md)をご覧ください。 |
| `TSV` | 各テキストの表形式版。1行に1語。 |
| `JSON_and_JSONL/JSON` | 各テキストを一つのJSON文書にしたもの。章の中に節があり、節の中に語があります。 |
| `JSON_and_JSONL/JSONL` | 各テキストのJSON Lines版。1行に1語。 |

TSV・JSON・JSONLは、各語について次の情報を収めています。

- テキスト内の通し番号（`i`）
- 章（`surah`）と節（`aya`）
- すべての記号を含む語（`word`）
- ラスム（`rasm`）：点も記号も付けない、文字だけの骨格

章の冒頭の一行であるバスマラの語は、TSVとJSONLでは `basmala` で示され、節番号は0です。JSONでは、それらを別のリストに収めています。

この三つの形式には、それぞれ二つの版があります。`Text` は語をアラビア文字で収めたものです。`Unicode` は各語とそのラスムを文字コードで記したもので（例：`U+0628 U+0650`）、小さすぎて見えない記号や、テキストで使われている唯一の不可視文字も確認できます。

### ライセンス

ファイルはMITライセンスの下で公開しています（[LICENSE](LICENSE)を参照）。PDFのアラビア文字のフォント「Riwayat Naskh」は、Noto Naskh Arabicに手を加えたもので、SIL Open Font Licenseの下にあります。
