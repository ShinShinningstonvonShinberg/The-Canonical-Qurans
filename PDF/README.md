# The PDFs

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
