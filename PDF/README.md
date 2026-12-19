# The PDFs

[日本語](#日本語)

Each PDF carries its own text inside it, as an attached file: its Markdown file from the
[Markdown](../Markdown) folder, byte for byte. For example, `01_Abu_Amr_Duri.pdf` carries
`01_Abu_Amr_Duri.md`.

The attachment is there because copying Arabic out of a PDF does not give the exact text in
every PDF reader: in some, a letter's marks come out in a different order. The attached file
is the exact text.

## Getting the attached file out

- **In a PDF reader:** many readers show a PDF's attached files in a side panel, often marked
  with a paperclip, where the file can be saved.
- **With poppler:** `pdfdetach -saveall 01_Abu_Amr_Duri.pdf` saves `01_Abu_Amr_Duri.md` in the
  current folder.
- **With qpdf:** `qpdf --show-attachment=01_Abu_Amr_Duri.md 01_Abu_Amr_Duri.pdf > 01_Abu_Amr_Duri.md`

---

## 日本語

### PDFについて

各PDFには、そのPDF自身のテキストが添付ファイルとして収められています。[Markdown](../Markdown)フォルダにある同じ名前のMarkdownファイルと、1バイトも違わないファイルです。たとえば `01_Abu_Amr_Duri.pdf` には `01_Abu_Amr_Duri.md` が添付されています。

添付ファイルがあるのは、PDFからアラビア語をコピーしても、すべてのPDFリーダーで正確なテキストが得られるわけではないからです。リーダーによっては、文字に付く記号の順序が入れ替わります。添付ファイルが正確なテキストです。

### 添付ファイルの取り出し方

- **PDFリーダーで：** 多くのリーダーでは、PDFの添付ファイルがサイドパネルに表示され（クリップのアイコンが目印のことが多い）、そこから保存できます。
- **popplerで：** `pdfdetach -saveall 01_Abu_Amr_Duri.pdf` を実行すると、現在のフォルダに `01_Abu_Amr_Duri.md` が保存されます。
- **qpdfで：** `qpdf --show-attachment=01_Abu_Amr_Duri.md 01_Abu_Amr_Duri.pdf > 01_Abu_Amr_Duri.md`
